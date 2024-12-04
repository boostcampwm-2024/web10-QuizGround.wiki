

<html>
<body>
<!--StartFragment--><h2>📍 Redis 메모리 관리의 목표</h2>
<hr>
<h3>우리의 프로젝트 목표</h3>
<ul>
<li>한 게임방에서 200명이 원활히 플레이 하는 것!</li>
<li>이에 대해 게임방과 유저 정보가 생성되고,
게임 종료 후 필요 없는 정보가 계속 남아있게 된다면
redis의 메모리 사용량이 꾸준히 증가하여 원활한 게임이 어려워짐</li>
</ul>
<h3>요구사항</h3>
<ul>
<li>이 작업으로 인해 게임 진행 속도에 큰 영향을 주면 안된다.</li>
<li>진행 중인 게임, 플레이어 정보는 삭제되면 안된다.</li>
<li>연결이 종료된 사용자, 활동이 없는 게임 방의 정보는 바로바로 삭제되어야 한다.</li>
<li>이 작업으로 인해 기존 코드가 변경되면 안된다.</li>
</ul>
<h2>⏰ Redis 메모리 관리 Version 1 - <code>TTL</code></h2>
<hr>
<h3>매 10분마다 TTL이 없는 키들을 검사하고 TTL 설정</h3>
<pre><code class="language-tsx">/**
* 매 10분마다 TTL이 없는 키들을 검사하고 TTL 설정
*/
@Cron(CronExpression.EVERY_MINUTE)
async manageTTL(): Promise&lt;void&gt; {
   try {
       // 활성화된 방 목록 조회  
       const activeRooms: string[] = await this.redis.smembers(REDIS_KEY.ACTIVE_ROOMS);

       // 각 방에 대해 TTL 설정
       for (const roomId of activeRooms) {
           await this.setRoomTTL(roomId);
       }

       this.logger.verbose(`TTL 관리 완료: ${activeRooms.length}개 방 처리됨`);
   } catch (error) {
       this.logger.error('TTL 관리 실패', error?.message);
   }
}
</code></pre>
<p><img src="https://blog.kakaocdn.net/dn/djK3aU/btsKQwlFG0p/fHA6d62SRf7n3qBda9iPg1/img.png" alt="적용 후 redis data에 ttl이 적용된 모습"></p>
<p>적용 후 redis data에 ttl이 적용된 모습</p>
<h3>redis 메모리 관리 작업 때문에 redis 쓰기, 조회에 영향이 덜 가도록 수정</h3>
<ul>
<li>기존코드의 문제점
<ul>
<li>순차적인 expire 명령어 실행</li>
<li>한번에 많은 키를 처리</li>
</ul>
</li>
<li>해결책
<ul>
<li>
<p>SMEMBERS 대신 SCAN을 사용</p>
</li>
<li>
<p>Redis Pipeline으로 명령을 모아서 한번의 네트워크 요청으로 보내기</p>
</li>
<li>
<p>코드</p>
<pre><code class="language-tsx">@Cron(CronExpression.EVERY_MINUTE)
async manageTTL(): Promise&lt;void&gt; {
  try {
    // SCAN으로 활성 방 목록을 배치로 처리
    let cursor = '0';
    do {
      const [nextCursor, rooms] = await this.redis.scan(
        cursor,
        'MATCH',
        'Room:*',
        'COUNT',
        this.BATCH_SIZE
      );
      cursor = nextCursor;

      if (rooms.length &gt; 0) {
        await this.processBatch(rooms);
      }
    } while (cursor !== '0');

    this.logger.verbose('TTL 관리 완료');
  } catch (error) {
    this.logger.error('TTL 관리 실패', error?.message);
  }
}

/**
   * 배치 단위로 TTL 설정
   * Pipeline 사용으로 네트워크 요청 최소화
   */
  private async processBatch(rooms: string[]): Promise&lt;void&gt; {
    const pipeline = this.redis.pipeline();

    for (const roomKey of rooms) {
      const roomId = roomKey.split(':')[1];
      if (!roomId) {
        continue;
      }

      // 방 관련 기본 키들
      const baseKeys = [
        REDIS_KEY.ROOM(roomId),
        REDIS_KEY.ROOM_PLAYERS(roomId),
        REDIS_KEY.ROOM_LEADERBOARD(roomId),
        REDIS_KEY.ROOM_CURRENT_QUIZ(roomId)
      ];

      // TTL 설정을 파이프라인에 추가
      for (const key of baseKeys) {
        pipeline.expire(key, this.TTL.ROOM);
      }
    }

    // 파이프라인 실행
    await pipeline.exec();
  }

</code></pre>
</li>
</ul>
</li>
</ul>
<h3><strong>성능 차이 비교</strong></h3>

특성 | SMEMBERS | SCAN
-- | -- | --
작동 방식 | Atomic Operation (원자적 작업) | Non-Atomic Operation (비원자적 작업)
Blocking | 모든 데이터를 가져올 때까지 block | 1ms마다 체크하여 yield 가능
메모리 사용 | 모든 데이터를 한번에 메모리에 로드 | 배치 단위로 메모리 사용
결과 정확성 | 정확한 결과 보장 | 중복 데이터가 반환될 수 있음
성능 (소규모) | 빠름 (10,000개 미만 권장) | SMEMBERS보다 느림
성능 (대규모) | 매우 느림 (Redis 블로킹) | 점진적 처리로 안정적
메모리 점유 | 높음 | 낮음
사용 권장 상황 | 작은 데이터셋 (< 10,000) | 큰 데이터셋 (>= 10,000)
다른 명령어 실행 | 불가능 (블로킹) | 가능 (non-블로킹)


<h2><strong>🚀 Redis 메모리 관리 Version 2 -</strong> <code>lastActivityAt</code></h2>
<hr>
<ul>
<li>
<p>TTL 방식의 문제점</p>
<ul>
<li>방장이 잠수인 경우에 방 관련 데이터가 계속 남아있는 문제 발생</li>
<li>2시간 이상 게임 진행을 원하는 사용자인 경우, 2시간 후에는 접속이 끊기게 됨</li>
</ul>
</li>
<li>
<p>방법</p>
<ul>
<li><code>room.lastActivityAt</code>을 체크 후, <strong>30분이 지났으면</strong> 관련 정보(방, 플레이어, 퀴즈) 삭제하기</li>
</ul>
</li>
<li>
<p>설계</p>
<pre><code class="language-mermaid">flowchart TD
    A[플레이어 퇴장] --&gt;|마지막 플레이어| B[방 정리 이벤트 발생]
    C[방 비활성화] --&gt;|30분 경과| B
    B --&gt; D{Redis Pub/Sub}
    D --&gt; E[방 데이터 삭제]
    D --&gt; F[플레이어 데이터 삭제]
    D --&gt; G[퀴즈 데이터 삭제]
    E --&gt; H[정리 완료]
    F --&gt; H
    G --&gt; H
</code></pre>
<ul>
<li>이를 위해서 모든 활동이 발생할 때마다, 방의 활동 시간 업데이트를 하는 것으로 결정</li>
</ul>
</li>
<li>
<p>단점</p>
<ul>
<li>모든 서비스 메소드에 <code>lastActivityAt</code> 업데이트 코드를 추가해야 하는 문제 발생</li>
</ul>
</li>
</ul>
<h2>🎯 <code>인터셉터</code> 를 통해 서비스 코드를 순수 비즈니스 로직으로 유지하기</h2>
<hr>
<ul>
<li>
<p><code>인터셉터</code> 의미</p>
<ul>
<li>스프링의 AOP와 비슷한 개념</li>
<li>핵심 비즈니스 로직 외의 것 &amp;&amp; 공통 관심사를 처리해주는 기능</li>
</ul>
</li>
<li>
<p>인터셉터를 선택한 이유</p>
![image](https://github.com/user-attachments/assets/a75fa075-a928-4786-b6b3-fc994101d95e)
<ul>
<li>response를 조정할 수 있어서 향후 확장성 부분에서 인터셉터를 선택</li>
<li>향후 기획적 요구사항이 추가되더라도 유연하게 대응하기 쉬울것이라고 생각</li>
</ul>
</li>
<li>
<p>적용</p>
<ul>
<li>게이트웨이에 Interceptor를 달아주면,
모든 메소드가 실행될 때마다 인터셉터가 실행되고,
기존 코드는 순수한 비즈니스 코드만 남게 되고,
핵심 비즈니스 로직이 아닌 **<code>방 활성화 시간 갱신</code>**은 인터셉터에서 진행한다</li>
</ul>
</li>
<li>
<p>구현 코드</p>
<pre><code class="language-tsx">@UseInterceptors(SocketEventLoggerInterceptor) //기존코드에서 단 1줄 추가
@UseInterceptors(GameActivityInterceptor)
@UseFilters(new WsExceptionFilter())
@WebSocketGateway({
  cors: {
    origin: '*'
  },
  namespace: '/game'
})
export class GameGateway {
</code></pre>
<pre><code class="language-tsx">// 인터셉터
// 활동 시간 업데이트는 비즈니스 로직과 분리
import { CallHandler, ExecutionContext, Injectable, Logger, NestInterceptor } from '@nestjs/common';
import { of } from 'rxjs';
import { GameRoomService } from '../service/game.room.service';

@Injectable()
export class GameActivityInterceptor implements NestInterceptor {
  private readonly logger = new Logger(GameActivityInterceptor.name);

  constructor(private readonly gameRoomService: GameRoomService) {}

  async intercept(context: ExecutionContext, next: CallHandler) {
    // 핵심 로직 실행 전
    const before = Date.now();

    // 핵심 로직 실행
    const result = await next.handle().toPromise();

    // 활동 시간 업데이트 (부가 기능)
    const data = context.switchToWs().getData();
    if (data.gameId) {
      await this.gameRoomService.updateRoomActivity(data.gameId);
      this.logger.debug(`방 ${data.gameId} 활동시간 갱신 완료 / after ${Date.now() - before}ms`);
    }

    return of(result);
  }
}

</code></pre>
</li>
</ul>
<h3>lastActivityAt 의 단점</h3>
<ul>
<li>모든 사용자가 활동할 때마다(채팅, 이동 등) room의 lastActivityAt에 지속적 쓰기 작업이 일어남</li>
<li>개선
<ul>
<li>모든 방에는 방장이 1명 존재한다는 특징을 이용</li>
<li>방장이 활동할 때만 갱신하는 방법으로 개선하면 어떨까?</li>
</ul>
</li>
</ul>
<h2>⭐️ 결과</h2>
<hr>
<ol>
<li>한 기능을 만드는것에도 방법이 여러가지이다.</li>
<li>기존 코드를 수정하지 않고 성능이 좋은 방법을 선택하자라는 원칙을 배웠다.</li>
</ol>
<!-- notionvc: 43ed74b5-7280-44b5-ae0c-696671ed4ac6 --><!--EndFragment-->
</body>
</html>