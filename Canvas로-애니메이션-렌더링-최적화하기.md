<html>
<body>
<!--StartFragment--><h2>📍 개요</h2>

<ul>
<li>‘게임’이라는 특성 상 시각적인 효과가 중요함
<ul>
<li>퀴즈 정답 유무에 따라 참가자의 모든 캐릭터의 머리위에 (정답/오답) 이펙트를 표시하고자 애니메이션 도입</li>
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
<img src="https://github.com/user-attachments/assets/8083fd13-99d4-4119-b650-19c3e50ed211" width="45%" height="50%"/>
<img src="https://github.com/user-attachments/assets/b5762f8f-eaff-461d-be59-023ae39d6836" width="45%" height="50%"/>
<ul>
  <li>canvas 요소의 성능은 화면이 작거나, 픽셀 수가 많을 경우(&gt;10k)에 좋습니다.</li>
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
<li>Canvas는 <strong>픽셀 기반 (Raster-based)</strong>으로 동작한다.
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


<strong>SVG 테스트 결과<strong>


<img src="https://github.com/user-attachments/assets/c22c68f3-9d05-4098-8875-10ead0eceacf" width="35%" height="35%"/>
<img src="https://github.com/user-attachments/assets/e12db8db-b830-4a8a-9a07-6601c3d7ec73" width="35%" height="35%"/>

<strong>Canvas 테스트 결과<strong>

<img src="https://github.com/user-attachments/assets/5dacf6f1-fab2-4a30-99e7-35ac0e3742db" width="35%" height="35%"/>
<img src="https://github.com/user-attachments/assets/17f080c5-d2dc-4c18-a8af-055efe96288c" width="35%" height="35%"/>

- <strong>Canvas 에 비해 SVG 는 렌더링 소요시간이 크고 GPU 활용 측면에서도 부족함</strong>
---
<h2>비교 화면</h2>

<strong>Canvas 렌더링 방식<strong>

<img src="https://github.com/user-attachments/assets/37a1a2b6-6fd9-49b3-a027-bcf67f01f995" width="50%" height="50%"/>

<strong>SVG 렌더링 방식<strong>


<img src="https://github.com/user-attachments/assets/7824c679-f366-4384-a877-77a7b996fe93" width="50%" height="50%"/>


- <strong>Canvas 에 비해 SVG 는 채팅창 로드 속도와 캐릭터 움직임,  애니메이션이 버벅임</strong>
---
<h2>⭐️ 결론</h2>

<h3>요약</h3>
<ul>
<li>기존 svg 렌더링 방식을 canvas 렌더링 방식으로도록 변경하여 성능을 개선함.</li>
</ul>
<h3>레퍼런스</h3>
<p><a href="https://developer.mozilla.org/ko/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas">캔버스 최적화 - Web API | MDN</a></p>
<p><a href="https://www.tcpschool.com/html/html5_graphic_canvasVsSvg">코딩교육 티씨피스쿨</a></p>
<p><a href="https://www.lottiemizer.com/ko/">로티에마이저 - 로티 애니메이션 최적화하기</a></p>
<!-- notionvc: 7019c83a-7178-4779-9bcc-ea2b0ea6f6e7 --><!--EndFragment-->
</body>
