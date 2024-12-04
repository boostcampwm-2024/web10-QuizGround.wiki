<html>
<body>
<!--StartFragment--><h2>📍 개요</h2>

<ul>
<li>‘게임’이라는 특성 상 시각적인 효과가 중요함
<ul>
<li>퀴즈 정답 유무에 따라 참가자의 모든 캐릭터의 머리위에 (정답/오답) 이펙트를 표시하고자 Lottie 도입</li>
</ul>
</li>
</ul>
<h2>📑 문제</h2>

<ul>
<li>100명 이상의 플레이어가 게임에 참여한 경우 퀴즈가 끝날때마다 여러 이펙트가 동시에 작동하면서 부하가 생겨 화면이 느려지는 현상 확인</li>
</ul>
<p><img src="https://github.com/user-attachments/assets/0c62f941-356c-4d4d-b27e-1c5ff591c946" alt="image.png" style="width: 50px; height: auto;"></p>
<h2>💡 해결 방법</h2>

<ul>
<li>canvas를 활용하여 렌더링 성능을 개선하자</li>
<li>파일의 용량을 줄이자</li>
</ul>
<h2>🎨 <strong>Canvas vs SVG</strong></h2>
<p><strong>화면 크기 및 픽셀 수에 따른 렌더링 시간(rendering time)</strong></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/b1fdeab0-8c26-41ba-9527-faf1651d263b/b21c68d6-c0cf-49d4-8da5-cb56b906ea7b/image.png" alt="- canvas 요소의 성능은 화면이 작거나, 픽셀 수가 많을 경우(&gt;10k)에 좋습니다."></p>
<ul>
<li>canvas 요소의 성능은 화면이 작거나, 픽셀 수가 많을 경우(&gt;10k)에 좋습니다.</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/b1fdeab0-8c26-41ba-9527-faf1651d263b/f3829191-d196-4041-b736-b1c9ec6c6efe/image.png" alt="- svg 요소의 성능은 화면이 크거나, 픽셀 수가 적을 경우(&lt;10k)에 좋습니다."></p>
<ul>
<li>svg 요소의 성능은 화면이 크거나, 픽셀 수가 적을 경우(&lt;10k)에 좋습니다.</li>
</ul>


Canvas | SVG
-- | --
픽셀(pixel) 기반 | 모양(shape) 기반
단일 HTML 요소 | DOM의 일부분이 되는 다중 그래픽 요소
스크립트(script)를 통해서만 수정할 수 있음. | 스크립트(script) 및 CSS를 통해서도 수정할 수 있음.
그래픽이 주작업인 게임에 적합함. | 렌더링 영역이 넓은 응용 프로그램(application)에 적합함.


<h3>1. <strong>픽셀 기반 렌더링 (Raster Rendering)</strong></h3>
<ul>
<li>Canvas는 **픽셀 기반 (Raster-based)**으로 동작한다.
캔버스 자체는 HTML 문서 내에서 하나의 <code>&lt;canvas&gt;</code> 요소로 처리되며, 이 요소 안에 그려진 모든 그래픽 요소는 <strong>개별적인 DOM 노드로 관리되지 않는다</strong>.
대신, Canvas는 단일 그래픽 객체로 렌더링하여 <strong>GPU가 픽셀 단위로 작업</strong>을 수행할 수 있게 한다.</li>
<li>픽셀 단위의 작업이기 때문에, 한 번 그린 요소는 다시 캔버스를 지우지 않는 한 그대로 유지된다.
이로 인해 <strong>DOM 요소 개수나 상태 관리에 의한 오버헤드가 발생하지 않아</strong> 렌더링 속도가 더 빠르다.</li>
</ul>
<h3>2. <strong>GPU 가속 활용</strong></h3>
<ul>
<li>대부분의 현대 브라우저는 Canvas 렌더링 시 <strong>GPU 가속</strong>을 사용하여 그래픽 작업을 처리한다.
특히, 애니메이션이나 많은 객체가 움직이는 경우, GPU 가속 덕분에 렌더링이 더 원활하게 수행된다.</li>
<li>반면, SVG와 HTML은 GPU 가속을 사용할 수는 있지만, <strong>개별 DOM 노드 관리에 대한 부담으로 인해 GPU 가속의 효과가 제한적</strong>이다.</li>
</ul>
<h3>✨ 우리 프로젝트에서는?</h3>

<ul>
<li>최대 200명의 참여자가 캐릭터를 실시간으로 조작하는데 1초에 60프레임을 제공한다고 가정했을 때</li>
<li>Canvas는 HTML이나 SVG보다 <strong>더 빠른 재렌더링 성능</strong>을 제공하기 때문에,</li>
<li>실시간 데이터에 맞춰 빈번하게 업데이트해야 하는 상황에 Canvas를 사용하는 것이 적합</li>
</ul>
<h3>🎿 파일용량 최적화</h3>

<ul>
<li>파일이 크면 사용자 환경이 나빠지고 로딩 시간이 느려질 수 있음</li>
<li>해결방안
<ul>
<li>현재 json방식의 다음과 같은 이점으로 dotLottie는 사용하지 않기로 결정
<ul>
<li><code>lottie.json</code>은 Lottie 애니메이션의 기본 형식으로, 거의 모든 Lottie 라이브러리에서 지원되며 이는 다양한 애니메이션 플랫폼과
툴에서 일관되게 사용할수 있고 높은 호환성을 보장</li>
<li>추가적인 변환 과정 없이 JSON 파일을 쉽게 로드하고 렌더링할 수 있어 개발 과정의 간단함</li>
</ul>
</li>
<li><strong>Lottiemizer</strong>
<ul>
<li>압축 알고리즘을 사용하여 애니메이션 품질 저하 없이 로티 파일의 파일 크기를 줄여줌</li>
<li>이로 인해 사용자 환경이 개선되고 로딩 시간이 단축됨</li>
<li>파일 크기와 DOM 노드가 줄어들어 다양한 플랫폼에서 더 원활하게 재생되고 성능이 향상됨</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>🎃 적용 방법</h2>

<ul>
<li><strong>DOM 직접 접근을 위한 <code>ref</code> 사용</strong>
<ul>
<li>React는 Virtual DOM을 기반으로 작동하기 때문에 특정 DOM 요소에 직접 접근해야 할 경우, **<code>useRef</code>**를 활용</li>
</ul>
</li>
<li><strong>초기화 및 관리</strong>
<ul>
<li><strong><code>lottie-web</code></strong> 라이브러리를 활용해, **<code>ref</code>**를 통해 참조된 DOM 요소에 Lottie 애니메이션을 렌더링</li>
</ul>
</li>
<li><strong><code>useEffect</code>로 애니메이션 초기화</strong>
<ul>
<li>React의 생명주기를 고려하여 <strong><code>useEffect</code></strong> 내부에서 Lottie를 초기화.</li>
</ul>
</li>
<li><strong>클린업 처리</strong>
<ul>
<li><strong><code>return</code></strong> 문에서 **<code>animation.destroy()</code>**를 호출하여 메모리 누수를 방지.</li>
</ul>
</li>
</ul>
<pre><code class="language-tsx">  // Lottie 요소를 렌더링할 DOM 요소에 대한 참조
  const effectRef = useRef(null);
  
  useEffect(() =&gt; {
    if (showEffect &amp;&amp; effectRef.current) {
      const animation = lottie.loadAnimation({
        container: effectRef.current,
        renderer: 'canvas',
        loop: true,
        autoplay: true,
        animationData: effectData
      });

      const timer = setTimeout(() =&gt; {
        setShowEffect(false);
        animation.stop();
      }, 5000);

      return () =&gt; {
        animation.destroy();
        clearTimeout(timer);
      };
    }
  }, [showEffect, effectData]);
</code></pre>
<h3>⛄ 성능 개선 결과 ( 100명 참여 시 )</h3>

<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/b1fdeab0-8c26-41ba-9527-faf1651d263b/fc95ccea-67ed-4d0b-82e1-c1122461bf86/new(svg%EC%84%B1%EB%8A%A5%EC%B8%A1%EC%A0%95_%EC%9A%94%EC%95%BD).jpg" alt="SVG 테스트 결과"></p>
<p>SVG 테스트 결과</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/b1fdeab0-8c26-41ba-9527-faf1651d263b/bccd940b-f9cd-4c75-87a3-8adc9d026b41/new(canvas%EC%84%B1%EB%8A%A5%EC%B8%A1%EC%A0%95_%EC%9A%94%EC%95%BD).jpg" alt="Canvas 테스트 결과"></p>
<p>Canvas 테스트 결과</p>
<h3>프레임 비교</h3>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/b1fdeab0-8c26-41ba-9527-faf1651d263b/b73d9387-b51d-4bbe-9e0e-7f02e366a013/svg%ED%94%84%EB%A0%88%EC%9E%84.jpg" alt="SVG 렌더링 (90~120)"></p>
<p>SVG 렌더링 (90~120)</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/b1fdeab0-8c26-41ba-9527-faf1651d263b/9928e931-bbea-4ac7-b97f-287b35eca210/canvas%ED%94%84%EB%A0%88%EC%9E%84.jpg" alt="Canvas 렌더링 (45~50)"></p>
<p>Canvas 렌더링 (45~50)</p>
<ul>
<li><strong>Canvas</strong>는 <strong>SVG보다 약 20% 적은 메모리</strong>를 사용</li>
<li><strong>FPS (초당 프레임)</strong>
<ul>
<li>FPS는 화면이 초당 몇 번 업데이트되는지를 나타내는 지표</li>
<li>Canvas의 FPS(45~50)는 안정적이고 일관된 프레임 속도를 제공하여 <strong>체감 성능이 훨씬 더 쾌적함</strong>
반면, SVG는 FPS(90~120)는 높아도 <strong>불규칙한 프레임과 과도한 오버헤드로 인해 버벅임이 발생</strong></li>
</ul>
</li>
</ul>
<h3>비교 화면</h3>

<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/b1fdeab0-8c26-41ba-9527-faf1651d263b/c211afaa-9674-4f70-a133-7e95d033856a/svg%EB%A0%8C%EB%8D%94%EB%A7%81%ED%99%94%EB%A9%B4.gif" alt="SVG 렌더링 화면"></p>
<p>SVG 렌더링 화면</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/b1fdeab0-8c26-41ba-9527-faf1651d263b/6ac9ac2a-3673-4acd-a1b7-b2e2be925f99/canvas%EB%A0%8C%EB%8D%94%EB%A7%81%ED%99%94%EB%A9%B4.gif" alt="Canvas 렌더링 화면"></p>
<p>Canvas 렌더링 화면</p>
<ul>
<li><strong>Canvas 에 비해 SVG 는 채팅창 로드 속도와 캐릭터 움직임,  애니메이션이 버벅임</strong></li>
</ul>
<h2>⭐️ 결론</h2>

<h3>요약</h3>
<ul>
<li>기존 svg 렌더링 방식을 canvas로 렌더링하도록 변경하여 성능을 개선함.</li>
</ul>
<h3>레퍼런스</h3>
<p><a href="https://developer.mozilla.org/ko/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas">캔버스 최적화 - Web API | MDN</a></p>
<p><a href="https://www.tcpschool.com/html/html5_graphic_canvasVsSvg">코딩교육 티씨피스쿨</a></p>
<p><a href="https://www.lottiemizer.com/ko/">로티에마이저 - 로티 애니메이션 최적화하기</a></p>
<!-- notionvc: 7019c83a-7178-4779-9bcc-ea2b0ea6f6e7 --><!--EndFragment-->
</body>
