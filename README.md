<p align="center">
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/cover/cover-mobile.svg">
    <img src="assets/cover/cover.svg" width="1280" alt="DOMADO PROJECT 표지. 검은 우주 한가운데 커다란 토마토가 떠 있고, 신호등과 NIHON 말풍선, 픽셀 토마토, 파란 teum 로고가 입체 아이콘으로 둘레를 떠다닙니다. ‘상상을 현실로, AI와 함께 처음부터 끝까지.’라고 적혀 있습니다.">
  </picture>
</p>

# DOMADO PROJECT

> **우주에 떠 있는 아이콘을 눌러 보며, 도마도가 만든 서비스를 만나고 바로 써 볼 수 있습니다.**

<br>

도마도 프로젝트는 상상하고 기획한 것을 AI 에이전트와 함께 설계부터 구현, 배포, 운영까지 전부 맡아 만드는 브랜딩 프로젝트입니다.

그동안 만든 서비스와 개발 기록을 3D 공간에 띄워 놓은 웹사이트입니다.<br>
설치나 로그인 없이, 컴퓨터와 휴대폰 브라우저에서 바로 열립니다.<br>
기획부터 3D 아이콘, 디자인, 개발, 배포까지 담당하였습니다.

<br>

[우주로 들어가기 ↗](https://domado-project.site/)

<br>

**▎[우주를 이렇게 둘러보세요](#--우주를-이렇게-둘러보세요)**

- [처음 들어갈 때](#처음-들어갈-때) · 금속 토마토 돌려 보기
- [아이콘 사이를 날아다닐 때](#아이콘-사이를-날아다닐-때) · 끌어서 돌리고 멀리 물러나기
- [궁금한 아이콘을 만났을 때](#궁금한-아이콘을-만났을-때) · 눌러서 소개 카드 열기
- [써 보고 싶은 서비스를 찾을 때](#써-보고-싶은-서비스를-찾을-때) · 네 가지 서비스 바로 써 보기
- [글로 바로 읽고 싶을 때](#글로-바로-읽고-싶을-때) · 프로젝트 열 개를 차례로 읽기
- [휴대폰으로 볼 때](#휴대폰으로-볼-때) · 두드려서 이름 보기
- [말을 걸고 싶을 때](#말을-걸고-싶을-때) · 종이비행기로 편지 보내기

<br>

**▎[설계와 성능 개선](#-설계와-성능-개선-)**

- [3D 파일 없이 아이콘 만들기](#3d-파일-없이-아이콘-만들기) · 아이콘 13종을 만드는 코드 **8.6KB**
- [카드를 읽는 동안 그리지 않기](#카드를-읽는-동안-그리지-않기) · 10초 동안 그린 횟수 **600번 → 0번**
- [같은 모양 나눠 쓰기](#같은-모양-나눠-쓰기) · 아이콘과 장식 315개를 모양 **71개**로
- [전체 구조](#전체-구조) · 서버 없이 파일만 받아 열기
- [어디서 끌어도 똑같이 돌리기](#어디서-끌어도-똑같이-돌리기) · 가까이서도 멀리서도 100px에 **40°**
- [휴대폰에서는 덜 그리기](#휴대폰에서는-덜-그리기) · 칠하는 점을 **4분의 1**로
- [화면이 바뀌어도 음악 잇기](#화면이-바뀌어도-음악-잇기) · 다음 곡을 화면보다 **1.4초** 먼저 틀기
- [보내지 못한 편지 지키기](#보내지-못한-편지-지키기) · 전송 실패 **3가지** 모두 글 남기기

<br>

**▎[만든 사람과 사용한 기술](#만든-사람과-사용한-기술)**

<br>

<h1 align="center"> 🪐 우주를 이렇게 둘러보세요.</h1>

<p align="center">상상한 것을 하나씩 만들어 온 이야기를, 영상으로 먼저 만나 보세요.</p>

https://github.com/user-attachments/assets/bb943955-72db-4e1c-a017-0a131ba3943e

<br>

<p align="center">우주를 돌려 보다가 눈에 띈 아이콘을 눌러 봅니다.</p>

<p align="center">
  <a href="https://domado-project.site/"><picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 640px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/tour-still-mobile.webp" width="100%">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/tour-still.webp" width="100%">
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/tour-mobile.webp" width="100%">
    <img src="assets/scenes/tour.webp" width="100%" alt="실제 화면이 움직이는 그림. 공간을 끌어 돌리면 떠 있는 아이콘들이 함께 돌고, 빨간 NIHON 아이콘에 다가가면 이름이 뜹니다. 누르면 소개 카드가 열리고, 닫으면 다시 공간이 돕니다.">
  </picture></a>
</p>

<br>

## ▎처음 들어갈 때

<a href="https://domado-project.site/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/entry.webp" width="100%"><img align="right" src="assets/scenes/entry.webp" width="340" alt="첫 화면. 검은 바탕에 은빛 금속 토마토가 떠 있고, 아래에 ‘상상한 모든 것을, 현실로.’와 Explore가 보입니다."></picture></a>

주소를 열면 검은 화면에 금속 토마토 하나가 떠 있습니다.

잡고 돌려 보세요.<br>
손을 놓아도 돌리던 방향으로 계속 돕니다.

이제 아래의 **Explore**를 누르세요.<br>
짧은 인트로가 지나가면 음악과 함께 우주가 열립니다.

조용히 보고 싶으면 오른쪽 아래 스피커를 눌러 음악을 끄세요.

[토마토 돌려 보기 ↗](https://domado-project.site/)

<br clear="all">

## ▎아이콘 사이를 날아다닐 때

<a href="https://domado-project.site/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/fly.webp" width="100%"><img align="right" src="assets/scenes/fly.webp" width="340" alt="끝까지 물러나서 본 공간. 흩어져 있던 토마토와 신호등, 냄비, 종이비행기 같은 아이콘이 둥글게 모여 있습니다."></picture></a>

앞뒤와 위아래, 어디를 봐도 아이콘이 떠 있습니다.

마우스로 끌면 공간이 돌고, 휠을 굴리면 아이콘 사이로 들어갑니다.<br>
반대로 끝까지 물러나 보세요.<br>
흩어져 있던 아이콘이 둥글게 모여 보입니다.

가만히 두면 공간이 천천히 돕니다.<br>
멈춰 놓고 보려면 빈 곳을 한 번 누르고 **스페이스**를 누르세요.

너무 멀리 왔다면 **Home** 키를 누르세요.<br>
처음 자리로 돌아옵니다.<br>
맥북에서는 **fn**과 **←**를 함께 누르면 됩니다.

[우주 돌려 보기 ↗](https://domado-project.site/)

<br clear="all">

## ▎궁금한 아이콘을 만났을 때

<a href="https://domado-project.site/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/card.webp" width="100%"><img align="right" src="assets/scenes/card.webp" width="340" alt="아이콘을 누르면 열리는 NIHON 소개 카드. 빨간 말풍선 로고 아래 ‘말이 서툴러도, 여행은 즐겁게.’라는 제목과 짧은 설명, NIHON 만나보기 버튼이 있습니다."></picture></a>

떠다니는 아이콘 사이로 흰 말풍선이 그려진 빨간 아이콘이 보입니다.

마우스를 올리면 **NIHON**이라는 이름이 뜹니다.<br>
누르면 소개 카드가 열립니다.

**“말이 서툴러도, 여행은 즐겁게.”**

일본에서 들을 말과 할 말을 알려 주는 여행 회화 앱입니다.<br>
마음에 들면 카드 아래 **NIHON 만나보기**를 누르세요.<br>
새 탭에서 바로 써 볼 수 있습니다.

신호등은 건드리면 불이 켜지고, 냄비에서는 김이 오릅니다.<br>
다른 아이콘도 하나씩 건드려 보세요.

[아이콘 눌러 보기 ↗](https://domado-project.site/)

<br clear="all">

## ▎써 보고 싶은 서비스를 찾을 때

지금 바로 써 볼 수 있는 서비스는 네 가지입니다.<br>
모두 설치 없이 브라우저에서 열립니다.

<table>
  <tr>
    <td width="84" align="center"><a href="https://nihon.today/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/icons/nihon.webp" width="58"><img src="assets/icons/nihon.webp" width="84" alt="빨간 바탕에 흰 말풍선이 그려진 NIHON 아이콘"></picture></a></td>
    <td><strong>NIHON</strong><br>일본에서 들을 말과 할 말을 한글 발음과 목소리로 알려 주는 여행 회화 앱입니다.<br><a href="https://apps.apple.com/kr/app/nihon-%EC%9D%BC%EB%B3%B8-%EC%97%AC%ED%96%89-%EC%9D%BC%EB%B3%B8%EC%96%B4-%ED%9A%8C%ED%99%94/id6840589134">App Store ↗</a> · <a href="https://nihon.today/">웹에서 쓰기 ↗</a> · <a href="https://github.com/DOMADO-PROJECT/NIHON">만든 이야기 ↗</a></td>
  </tr>
  <tr>
    <td width="84" align="center"><a href="https://teum.today/demo"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/icons/teum.webp" width="58"><img src="assets/icons/teum.webp" width="84" alt="파란 두 조각 사이에 틈이 난 teum 아이콘"></picture></a></td>
    <td><strong>teum.(틈)</strong><br>공개하기 전에, 코드의 위험한 줄을 찾아 줍니다.<br>샘플 결과는 누구나 볼 수 있고, 내 코드 점검은 승인된 계정으로 합니다.<br><a href="https://teum.today/demo">샘플 보기 ↗</a> · <a href="https://github.com/DOMADO-PROJECT/teum">만든 이야기 ↗</a></td>
  </tr>
  <tr>
    <td width="84" align="center"><a href="https://www.phishing-signal.site/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/icons/signal.webp" width="58"><img src="assets/icons/signal.webp" width="84" alt="빨강, 노랑, 초록 불이 달린 피싱 신호등 아이콘"></picture></a></td>
    <td><strong>피싱 신호등</strong><br>받은 문자에 위험 신호가 있는지, 돈을 보내기 전에 확인해 줍니다.<br><a href="https://www.phishing-signal.site/">써 보기 ↗</a> · <a href="https://github.com/DOMADO-PROJECT/phishing-signal">만든 이야기 ↗</a></td>
  </tr>
  <tr>
    <td width="84" align="center"><a href="https://domado.me/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/icons/world.webp" width="58"><img src="assets/icons/world.webp" width="84" alt="네모난 픽셀로 만든 DOMADO WORLD 토마토 아이콘"></picture></a></td>
    <td><strong>DOMADO WORLD</strong><br>픽셀 마을을 걸어 다니며 개발자 도마도를 알아 갑니다.<br><a href="https://domado.me/">마을 들어가기 ↗</a> · <a href="https://github.com/DOMADO-PROJECT/domado-world">만든 이야기 ↗</a></td>
  </tr>
</table>

<br>

## ▎글로 바로 읽고 싶을 때

<a href="https://domado-project.site/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/read.webp" width="100%"><img align="right" src="assets/scenes/read.webp" width="340" alt="프로젝트 소개에서 On-Premises를 고른 화면. 하늘색 서버 아이콘 아래 ‘만드는 순간부터, 운영하는 시간까지.’라는 제목과 설명, 더 자세히 알아보기 버튼이 있습니다."></picture></a>

아이콘을 찾아다니기보다 한자리에서 훑어보고 싶을 때가 있습니다.

오른쪽 위 **프로젝트 소개**를 누르세요.<br>
카드 위쪽에 프로젝트 이름이 한 줄로 나옵니다.<br>
옆으로 밀면 열 개를 모두 볼 수 있고, 이름을 누를 때마다 소개가 바뀝니다.

**On-Premises**를 고르면 서버를 직접 꾸려 운영한 이야기가 나옵니다.<br>
**Watch**와 **Recipe**는 팀으로 만들었기 때문에 맡은 일을 함께 적었습니다.

이런 기록을 더 읽고 싶으면 카드 아래 **더 자세히 알아보기**를 누르세요.<br>
만든 과정을 적은 글이 새 탭으로 열립니다.

[사이트에서 보기 ↗](https://domado-project.site/)

<br clear="all">

## ▎휴대폰으로 볼 때

<a href="https://domado-project.site/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/phone.webp" width="100%"><img align="right" src="assets/scenes/phone.webp" width="340" alt="휴대폰에서 NIHON 아이콘을 두드린 화면. 아이콘 위에 ‘NIHON ↗’라고 적힌 흰 이름표가 떠 있습니다."></picture></a>

휴대폰에서는 손가락으로 우주를 돌립니다.

한 손가락으로 밀면 공간이 돌고, 두 손가락을 벌리면 가까이 다가갑니다.

아이콘을 톡 두드리면 이름이 먼저 뜹니다.<br>
**NIHON ↗**처럼 화살표가 붙은 이름을 누르면 소개 카드가 열립니다.

작은 화면에서는 [아이콘을 조금 덜 띄웁니다](#휴대폰에서는-덜-그리기).<br>
손가락으로 고르기 쉽고 그릴 것도 줄어듭니다.

[휴대폰에서 열기 ↗](https://domado-project.site/)

<br clear="all">

## ▎말을 걸고 싶을 때

<a href="https://domado-project.site/"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/letter.webp" width="100%"><img align="right" src="assets/scenes/letter.webp" width="340" alt="종이비행기로 여는 편지 카드. ‘편하게 말을 걸어주세요.’라는 제목 아래 이름과 답장받을 이메일을 적는 칸이 있습니다."></picture></a>

둘러보다가 함께 만들고 싶은 서비스가 떠올랐다면 종이비행기를 찾아보세요.

누르면 **연락하기**라는 이름이 뜹니다.<br>
그 이름을 누르면 편지 카드가 열립니다.

> **편하게 말을 걸어주세요.**

답장받을 이메일과 내용만 적으면 됩니다.<br>
편지가 전해지면 종이비행기가 날아갑니다.<br>
보내지 못했을 때도 [쓴 글은 그대로 남습니다](#보내지-못한-편지-지키기).

종이비행기가 잘 안 보이면 왼쪽 위 토마토를 누르고 **Contact**를 고르세요.

[편지 쓰러 가기 ↗](https://domado-project.site/)

<br clear="all">

## ▎들르기 전에 알아 둘 것

<table>
  <tr><th align="left" nowrap>볼 수 있는<br>기기</th><td>3D를 보여 줄 수 있는 컴퓨터와 휴대폰 브라우저에서 열립니다.<br>3D가 열리지 않는 기기에서도 <strong>프로젝트 소개</strong>는 읽을 수 있습니다.</td></tr>
  <tr><th align="left" nowrap>받는 양</th><td>첫 화면까지 0.9MB입니다.<br>Explore를 누르면 음악 2.4MB를 더 받습니다.</td></tr>
  <tr><th align="left" nowrap>소리</th><td>Explore를 누르면 음악이 나옵니다.<br>오른쪽 아래 스피커로 끄고 켤 수 있고, 다른 탭으로 가면 멈춥니다.</td></tr>
  <tr><th align="left" nowrap>움직임</th><td>기기에서 동작 줄이기를 켜 두면 공간이 저절로 돌지 않습니다.</td></tr>
  <tr><th align="left" nowrap>키보드</th><td>방향키로 돌리고 <code>+</code>와 <code>-</code>로 다가가거나 물러납니다.</td></tr>
  <tr><th align="left" nowrap>개인정보</th><td>편지에 적은 이름과 이메일, 내용은 EmailJS를 거쳐 전해집니다.<br>방문 통계는 Vercel로 모읍니다.</td></tr>
</table>

<br>

## ▎우주 한눈에 보기

공간에 떠 있는 아이콘은 열세 가지입니다.<br>
바로 써 보는 서비스가 넷, 만든 기록이 여섯, 소식과 연락이 셋입니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/guide-mobile.svg">
    <img src="assets/diagrams/guide.svg" width="1280" alt="아이콘 13종을 세 묶음으로 나눈 지도. 바로 써 보는 서비스는 NIHON, teum.(틈), 피싱 신호등, DOMADO WORLD입니다. 만든 기록은 DOMADO 포트폴리오, Realtime, On-Premises, Watch, Recipe, Refactoring입니다. 소식과 연락은 GitHub, 벨로그, 종이비행기입니다.">
  </picture>
</p>

아이콘을 누르면 소개 카드가 먼저 열리고, 카드에서 서비스나 글로 이어집니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/flow-mobile.svg">
    <img src="assets/diagrams/flow.svg" width="1280" alt="실제 화면으로 본 이용 흐름. 첫 화면에서 토마토를 돌려 보고 Explore를 누르면 공간이 열립니다. 아이콘을 누르면 소개 카드가 열리고, 카드에서 서비스를 새 탭으로 엽니다. 프로젝트 소개를 누르면 열 개를 글로 읽고, 종이비행기를 누르면 편지를 씁니다.">
  </picture>
</p>

<details>
<summary>컴퓨터 화면 여덟 장 펼쳐 보기</summary>

<br>

<p>
  <picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/desktop-entry.webp" width="100%"><img src="assets/scenes/desktop-entry.webp" width="49%" alt="첫 화면. 금속 토마토 아래에 ‘상상한 모든 것을, 현실로.’와 Explore가 있습니다."></picture>
  <picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/desktop-space.webp" width="100%"><img src="assets/scenes/desktop-space.webp" width="49%" alt="공간에 막 들어선 화면. 가운데 DOMADO PROJECT라는 이름을 둘러싸고 아이콘이 떠 있습니다."></picture>
  <picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/desktop-label.webp" width="100%"><img src="assets/scenes/desktop-label.webp" width="49%" alt="NIHON 아이콘에 마우스를 올려 이름이 뜬 화면."></picture>
  <picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/desktop-card.webp" width="100%"><img src="assets/scenes/desktop-card.webp" width="49%" alt="NIHON 소개 카드가 열린 화면. 뒤의 공간은 흐리게 보입니다."></picture>
  <picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/desktop-far.webp" width="100%"><img src="assets/scenes/desktop-far.webp" width="49%" alt="끝까지 물러나 아이콘이 둥글게 모여 보이는 화면."></picture>
  <picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/desktop-read.webp" width="100%"><img src="assets/scenes/desktop-read.webp" width="49%" alt="프로젝트 소개를 누른 화면. 프로젝트 이름이 카드 위쪽에 나란히 있습니다."></picture>
  <picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/desktop-menu.webp" width="100%"><img src="assets/scenes/desktop-menu.webp" width="49%" alt="왼쪽 위 토마토를 누른 메뉴. 인트로, GitHub, Contact 가운데 고를 수 있습니다."></picture>
  <picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/desktop-letter.webp" width="100%"><img src="assets/scenes/desktop-letter.webp" width="49%" alt="편지 카드가 열린 화면. 이름과 이메일, 내용을 적는 칸이 있습니다."></picture>
</p>

</details>

[아이콘마다 이어지는 곳](docs/DETAILS.md#아이콘-13종이-이어지는-곳) · [공간을 움직이는 방법](docs/DETAILS.md#공간을-움직이는-방법) · [건드리면 보이는 반응](docs/DETAILS.md#건드리면-보이는-반응)

<br>

<h1 align="center">〔 설계와 성능 개선 〕</h1>

<p align="center">여기서부터는 사이트를 만든 이야기입니다.<br>3D 화면이 가볍게 열리고, 읽을 때는 조용히 쉬도록 만들었습니다.<br>숫자를 잰 방법은 <a href="docs/VALIDATION.md">측정·검증 기록</a>에 있습니다.</p>

<br>

## ▎3D 파일 없이 아이콘 만들기

우주에 떠 있는 아이콘 열세 가지는 모두 입체입니다.<br>
이런 입체는 보통 3D 프로그램으로 만든 파일을 내려받아 보여 줍니다.<br>
같은 아이콘을 그런 파일로 내보내 보니 압축해도 2.5MB였습니다.<br>
지금 첫 화면까지 받는 파일을 모두 합친 0.9MB보다 큽니다.

그래서 파일 대신 **만드는 방법**을 보냅니다.<br>
브라우저가 코드를 읽고 그 자리에서 아이콘을 빚습니다.

- **로고에 두께 주기** · teum, WORLD, NIHON은 로고 선을 그대로 따라 두툼하게 만듭니다.
- **공을 눌러 빚기** · 토마토는 공을 눌러 골을 내고 꼭지와 잎을 얹습니다.
- **단면을 한 바퀴 돌리기** · 냄비는 옆에서 자른 모양 하나를 빙 돌려 만듭니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/icons-mobile.svg">
    <img src="assets/diagrams/icons.svg" width="1280" alt="납작한 NIHON 로고는 두께를 얻고, 공은 눌려서 토마토가 되고, 냄비 단면은 한 바퀴 돌아 냄비가 됩니다. 아이콘 13종은 조각 110개로 이루어졌고, 만드는 코드는 압축해 8.6KB입니다. 같은 아이콘을 3D 파일로 내보내면 2.5MB입니다. 모양을 계산하는 데는 52ms가 걸렸습니다.">
  </picture>
</p>

아이콘 13종을 만드는 코드는 압축하면 **8.6KB**입니다.<br>
코드와 3D 파일은 같은 방식(gzip)으로 압축해 견줬습니다.<br>
3D 파일은 사이트가 쓰는 방식(Brotli)으로 압축해도 1.5MB이고, 3D 전용 압축(Draco)은 쓰지 않았습니다.

대신 사이트에 들어올 때마다 브라우저가 모양을 새로 계산합니다.<br>
M4 Pro Mac의 Chromium에서는 52ms가 걸렸습니다.

[크기와 시간을 잰 조건](docs/VALIDATION.md#아이콘-코드와-3d-파일의-크기) · [아이콘마다 쓴 조각](docs/DETAILS.md#아이콘마다-쓴-조각)

<br>

## ▎카드를 읽는 동안 그리지 않기

우주는 가만히 두어도 천천히 돕니다.<br>
그러려면 화면을 1초에 60번쯤 새로 그려야 합니다.<br>
그런데 소개 카드를 읽을 때는 뒤의 공간이 흐려집니다.<br>
잘 보이지 않는 움직임까지 계속 그릴 까닭이 없습니다.

그래서 카드나 메뉴가 열리면 그리기를 멈춥니다.<br>
카드가 다 닫히면 멈춘 자리에서 다시 그립니다.<br>
스페이스로 멈춰 두었을 때와 다른 탭에 있을 때도 그리지 않습니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/pause-mobile.svg">
    <img src="assets/diagrams/pause.svg" width="1280" alt="10초 동안 화면을 새로 그린 횟수를 실제 화면 세 장과 함께 보여 줍니다. 공간을 둘러볼 때 600번, 소개 카드를 읽을 때 0번, 카드를 닫은 뒤 600번입니다. 휴대폰 화면 크기로 카드를 열었을 때, 스페이스로 멈췄을 때, 다른 탭에 있을 때도 0번입니다.">
  </picture>
</p>

카드를 열면 10초 동안 그린 횟수가 **600번에서 0번으로** 줄어듭니다.<br>
M4 Pro Mac의 Chromium에서 1440×900 창으로 세 번 잰 중앙값입니다.<br>
그동안 카드 뒤의 아이콘도 그 자리에 멈춰 있습니다.

[상태마다 그린 횟수](docs/VALIDATION.md#10초-동안-그린-횟수) · [멈추고 다시 그리는 때](docs/DETAILS.md#멈추고-다시-그리는-때)

<br>

## ▎같은 모양 나눠 쓰기

우주를 채우려면 같은 아이콘이 여러 개 필요합니다.<br>
토마토만 스물두 개이고, 다른 아이콘과 장식까지 모두 더하면 315개입니다.<br>
아이콘 하나도 조각 여러 개로 되어 있어서, 이어 붙인 조각은 모두 2,312개입니다.

조각마다 모양을 따로 만들면 그 데이터가 계산상 285MB나 됩니다.<br>
그래서 모양은 **71개**만 만들고 자리와 방향을 바꿔 여러 번 놓았습니다.<br>
이렇게 하면 모양 데이터는 10MB입니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/shapes-mobile.svg">
    <img src="assets/diagrams/shapes.svg" width="1280" alt="한 번만 만든 모양 71개가 부품처럼 놓여 있고, 그 모양을 나눠 쓴 아이콘과 장식 315개가 둥글게 모여 있습니다. 토마토와 신호등, NIHON은 각각 모양 3개로 22개씩 떠 있습니다. 신호등 세 개 가운데 건드린 하나만 불이 켜집니다.">
  </picture>
</p>

함께 쓰다 보면 생기는 문제도 있습니다.<br>
신호등 하나를 건드렸는데 스물두 개의 불이 한꺼번에 켜지면 안 됩니다.<br>
그래서 건드린 아이콘에만 색과 빛을 정한 값(재질)을 따로 만들어 줍니다.

아직 줄일 곳도 있습니다.<br>
모양은 나눠 써도 그리라는 명령은 화면에 보이는 조각마다 따로 보내서, 컴퓨터 화면에서는 한 번 그릴 때 평균 490번입니다.<br>
같은 조각을 묶어 한꺼번에 그리는 방법(InstancedMesh)은 아직 쓰지 않았습니다.

[모양과 조각을 센 방법](docs/VALIDATION.md#모양과-조각의-수) · [아이콘을 흩어 놓는 방법](docs/DETAILS.md#아이콘을-흩어-놓는-방법)

<br>

## ▎전체 구조

이 사이트에는 직접 돌리는 서버가 없습니다.<br>
브라우저가 파일을 받아 공간을 만들고, 끌거나 누를 때의 움직임도 모두 브라우저가 계산합니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/structure-mobile.svg">
    <img src="assets/diagrams/structure.svg" width="1280" alt="첫 화면까지 Three.js 437KB, 글꼴 386KB, 사이트 코드 44KB, HTML과 CSS 37KB, 그림 17KB를 받습니다. 모두 0.9MB이고, Explore를 누른 뒤 음악 두 곡 2.4MB를 더 받습니다. 브라우저가 이 파일로 공간을 만듭니다. 서비스와 기록은 새 탭으로 열리고, 편지는 EmailJS로, 방문 통계는 Vercel로 보냅니다.">
  </picture>
</p>

첫 화면까지 받는 파일은 모두 0.9MB입니다.<br>
더 큰 음악 파일은 Explore를 누른 다음에 받습니다.<br>
첫 화면만 보고 나가는 사람은 음악을 받지 않습니다.

서비스와 기록은 새 탭으로 엽니다.<br>
보고 돌아오면 둘러보던 우주가 그대로 있습니다.

서버가 없으니 편지를 전하는 일은 EmailJS에, 방문 통계는 Vercel에 맡겼습니다.

[받는 파일과 크기](docs/VALIDATION.md#받는-파일과-크기) · [파일마다 맡은 일](docs/DETAILS.md#파일마다-맡은-일)

<br>

## ▎어디서 끌어도 똑같이 돌리기

처음에는 같은 쪽으로 끌어도 공간이 도는 방향이 달랐습니다.<br>
아이콘 사이에 있을 때와 멀리 물러났을 때가 서로 반대였습니다.<br>
물러나면서 끌다 보면 공간이 갑자기 거꾸로 돌았습니다.

거리에 따라 방향을 뒤집는 계산이 들어 있었기 때문입니다.<br>
공간을 돌리는 대신, 보는 사람이 공간 둘레를 도는 방식으로 바꿨습니다.<br>
이제는 거리를 따지지 않아도 같은 손짓에 같은 방향으로 돕니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/drag-mobile.svg">
    <img src="assets/diagrams/drag.svg" width="1280" alt="오른쪽으로 100px 끌었을 때 공간이 도는 각도를 가운데에서 떨어진 거리마다 이은 그래프. 예전에는 아이콘 사이에서 반대 방향으로 9.9°, 물러난 자리에서 9.9°였고 아이콘 무리의 가장자리에서 방향이 뒤집혔습니다. 지금은 아홉 곳에서 39.9~40°로 거의 같습니다.">
  </picture>
</p>

창 높이만큼 끌면 공간이 한 바퀴 돕니다.<br>
높이가 900px인 창에서는 어디서나 100px에 **40°**입니다.<br>
예전에는 같은 창에서 아이콘 사이에 있으면 반대 방향으로 9.9°, 물러나면 9.9°를 돌았습니다.<br>
두 빌드를 1440×900 창에서 아홉 곳씩 쟀습니다.

위아래로는 60°까지만 기울어집니다.<br>
우주가 거꾸로 뒤집혀 보이지 않게 막아 두었습니다.

[거리마다 잰 각도](docs/VALIDATION.md#100px을-끌었을-때-도는-각도) · [끌기와 거리](docs/DETAILS.md#끌기와-거리)

<br>

## ▎휴대폰에서는 덜 그리기

휴대폰은 화면이 작아도 점이 촘촘합니다.<br>
390×844 크기에 배율이 3인 화면이라면, 한 번 그릴 때 점 297만 개를 칠해야 합니다.

그래서 폭이 640px 이하인 화면에서는 배율을 1.5까지만 씁니다.<br>
가로와 세로를 절반씩 줄여 그린 다음, 화면에 맞게 늘리는 셈입니다.<br>
아이콘과 장식도 315개에서 200개로 줄입니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/phone-mobile.svg">
    <img src="assets/diagrams/phone.svg" width="1280" alt="휴대폰 화면 속 NIHON 아이콘의 모서리를 점이 보일 만큼 키운 그림. 화면의 점을 모두 칠하면 297만 개, 지금은 74만 개입니다. 띄우는 아이콘과 장식은 315개에서 200개로, 한 번 그릴 때 보내는 명령은 292번에서 198번으로 줄었습니다.">
  </picture>
</p>

칠하는 점은 297만 개에서 74만 개로, **4분의 1**이 됐습니다.<br>
한 번 그릴 때 보내는 명령도 평균 292번에서 198번으로 줄었습니다.<br>
줄이지 않은 빌드를 따로 만들어 같은 화면 크기에서 비교한 값입니다.

대신 아이콘의 가장자리가 덜 또렷합니다.<br>
Mac에서 휴대폰 화면 크기로 쟀기 때문에, 실제 휴대폰에서 얼마나 빨라지는지는 알 수 없습니다.

[비교한 조건과 결과](docs/VALIDATION.md#휴대폰-화면-크기에서-그리는-양) · [휴대폰에서 줄인 것](docs/DETAILS.md#휴대폰에서-줄인-것)

<br>

## ▎화면이 바뀌어도 음악 잇기

인트로와 우주에는 서로 다른 곡이 흐릅니다.<br>
우주가 열린 다음에 새 곡을 시작하면 그 사이에 소리가 빕니다.

그래서 인트로가 끝나기 전에 다음 곡을 미리 시작합니다.<br>
인트로가 시작되고 5초쯤, 앞 곡이 거의 잦아들면 다음 곡이 작은 소리로 나옵니다.<br>
그 뒤 3.4초에 걸쳐 제 크기로 커집니다.<br>
화면이 바뀌는 순간에는 음악을 건드리지 않습니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/music-mobile.svg">
    <img src="assets/diagrams/music.svg" width="1280" alt="인트로가 시작된 뒤 10초 동안의 화면과 두 곡의 음량을 나란히 놓은 시간표. 인트로 곡이 거의 잦아든 5.0초에 다음 곡이 작은 소리로 시작하고, 화면은 6.4초에 우주로 바뀝니다. 다음 곡이 1.4초 먼저 시작해 새 화면에서도 이어집니다.">
  </picture>
</p>

다음 곡은 화면이 바뀌기 **1.4초** 전에 시작합니다.<br>
M4 Pro Mac의 Chromium에서 세 번 잰 중앙값이고, 화면이 바뀐 뒤 새로 시작한 곡은 없었습니다.

인터넷이 느려 3초 안에 음악을 받지 못하면 소리 없이 들어갑니다.<br>
음악은 오른쪽 아래 스피커로 다시 켤 수 있습니다.

[시작한 때를 잰 결과](docs/VALIDATION.md#음악이-시작한-때) · [음악이 이어지는 순서](docs/DETAILS.md#음악이-이어지는-순서)

<br>

## ▎보내지 못한 편지 지키기

편지를 다 썼는데 전송에 실패하고 글까지 지워지면, 다시 쓸 마음이 들지 않습니다.

그래서 보냈다는 답을 받은 다음에만 글 칸을 비웁니다.<br>
15초 동안 답이 없으면 더 기다리지 않고 다시 보낼 수 있게 합니다.<br>
**편지 보내기**를 여러 번 눌러도 요청은 한 번만 나갑니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/letter-mobile.svg">
    <img src="assets/diagrams/letter.svg" width="1280" alt="전송에 실패한 실제 편지 카드에 쓴 글이 그대로 남아 있습니다. 서버가 오류를 돌려줄 때, 인터넷이 끊겼을 때, 15초 동안 답이 없을 때 모두 글이 남습니다. 전송에 성공했을 때만 비행기가 떠나고 글 칸을 비웁니다.">
  </picture>
</p>

서버가 오류를 돌려줄 때, 인터넷이 끊겼을 때, 답이 없을 때를 하나씩 만들어 봤습니다.<br>
실패 **3가지** 모두 쓴 글이 남았고, 카드를 닫았다 다시 열어도 그대로였습니다.<br>
가짜 응답을 넣어 확인했고, 실제 편지는 보내지 않았습니다.

새로고침하면 글이 지워집니다.<br>
그래서 쓰던 글이 있으면 페이지를 떠나기 전에 한 번 더 묻습니다.

[실패를 만든 방법과 결과](docs/VALIDATION.md#편지-전송이-실패했을-때) · [편지가 전해지는 순서](docs/DETAILS.md#편지가-전해지는-순서)

<br>

## ▎만든 사람과 사용한 기술

<table>
  <tr><th align="left" nowrap>만든 사람</th><td><a href="https://domado-project.site/">DOMADO PROJECT ↗</a> · <a href="https://github.com/DO-MADO">GitHub ↗</a></td></tr>
  <tr><th align="left" nowrap>맡은 일</th><td>기획, 디자인, 3D 아이콘, 웹 개발, 배포(1인 제작, 2026년 10월 시작)</td></tr>
  <tr><th align="left" nowrap>웹</th><td>HTML, CSS, JavaScript(ES Modules), 프레임워크 없이 제작</td></tr>
  <tr><th align="left" nowrap>3D</th><td>Three.js 0.186, WebGL, OrbitControls(둘러보기), Raycaster(아이콘 고르기)</td></tr>
  <tr><th align="left" nowrap>소리</th><td>Web Audio API</td></tr>
  <tr><th align="left" nowrap>편지</th><td>EmailJS</td></tr>
  <tr><th align="left" nowrap>배포·통계</th><td>Vercel 정적 배포, Vercel Web Analytics</td></tr>
  <tr><th align="left" nowrap>자동 검사</th><td>Node.js 테스트 188개</td></tr>
</table>

이 저장소에는 서비스 소개와 설계 결정, 측정 기록을 공개합니다.<br>
소스 코드는 비공개 저장소에서 관리합니다.

[기능과 설계 자세히 보기](docs/DETAILS.md) · [측정·검증 기록](docs/VALIDATION.md)

<br>

**[우주로 들어가기 ↗](https://domado-project.site/)** · [맨 위로](#domado-project)
