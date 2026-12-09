---
layout: null
title: "황호성 · 비즈니스 전체 흐름을 설계하는 개발자"
description: "문제 정의부터 실험·제품화·운영까지 직접 맡는 개발자 황호성입니다. 1인 스튜디오 yetimates의 출시작과 단단이 실험 기록을 소개합니다."
---

{::nomarkdown}
<!doctype html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="color-scheme" content="light dark">
  <title>황호성 · 비즈니스 전체 흐름을 설계하는 개발자</title>
  <meta name="description" content="문제 정의부터 실험·제품화·운영까지 직접 맡는 개발자 황호성입니다. 1인 스튜디오 yetimates의 출시작과 단단이 실험 기록을 소개합니다.">
  <link rel="canonical" href="https://amansman77.github.io/">
  <meta property="og:title" content="황호성 · 비즈니스 전체 흐름을 설계하는 개발자">
  <meta property="og:description" content="문제 정의부터 실험·제품화·운영까지 직접 맡는 개발자 황호성입니다. 1인 스튜디오 yetimates의 출시작과 단단이 실험 기록을 소개합니다.">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://amansman77.github.io/">
  <meta property="og:image" content="https://amansman77.github.io/assets/images/og-image.jpg">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta property="og:locale" content="ko_KR">
  <meta name="twitter:card" content="summary_large_image">
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%23191f25'/%3E%3Ctext x='32' y='42' text-anchor='middle' font-family='sans-serif' font-size='27' font-weight='700' fill='white'%3EHH%3C/text%3E%3C/svg%3E">

  <!-- Google tag (gtag.js) -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-0B1H02T38L"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());

    gtag('config', 'G-0B1H02T38L');
  </script>

  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap"
    rel="stylesheet"
  />
  <link rel="stylesheet" href="assets/css/home.css">
  <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "Person",
      "name": "황호성",
      "url": "https://amansman77.github.io/",
      "sameAs": [
        "https://github.com/amansman77",
        "https://www.linkedin.com/in/hosung-hwang-916046184/"
      ]
    }
  </script>
</head>
<body>
  <a class="skip-link" href="#main">본문 바로가기</a>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="#intro">
        <span class="brand-mark" aria-hidden="true">HH</span>
        <span>
          <strong>황호성</strong>
          <span class="brand-caption">Product-minded Developer</span>
        </span>
      </a>
      <nav class="site-nav" aria-label="페이지 목차">
        <a href="#intro">소개</a>
        <a href="#shipped">출시작</a>
        <a href="#dandani">단단이</a>
        <a href="#building">키우는 것</a>
        <a href="#running">운영 중</a>
        <a href="#how">작업 방식</a>
        <a href="#past">지난 프로젝트</a>
        <a href="#career">경력</a>
      </nav>
      <a class="button contact" href="mailto:amansman77@gmail.com">Contact</a>
    </div>
  </header>

  <main class="container main" id="main" tabindex="-1">
    <section class="hero" id="intro" aria-labelledby="intro-title">
      <div class="hero-copy">
        <p class="eyebrow">비즈니스를 함께 만드는 개발자</p>
        <h1 id="intro-title">기획·개발·실험·운영까지<br>
          <mark>비즈니스 전체 흐름을 설계하는 개발자</mark>입니다.
        </h1>
        <p>문제 정의 → 실험 → 제품화 → 운영의 전 과정을 직접 설계하고 실행합니다. 2026년에는 1인 스튜디오 yetimates로 게임 2개와 앱 1개를 App Store에 냈고, 지금도 새 제품과 서비스를 만들며 실험하고 있습니다.</p>
        <div class="actions">
          <a class="button button-primary" href="#shipped">출시작 보기</a>
          <a class="button" href="https://dandani.yetimates.com/?utm_source=portfolio&amp;utm_medium=owned&amp;utm_campaign=portfolio_main" target="_blank" rel="noopener">단단이 바로 보기 ↗</a>
        </div>
      </div>
      <div class="hero-details">
        <div class="card profile-card">
          <h2 class="eyebrow">About</h2>
          <p><strong>이름</strong> · 황호성</p>
          <!-- CONFIRM: 대표 확인 필요 -->
          <p><strong>경력</strong> · {{ 'now' | date: '%Y' | minus: 2012 | plus: 1 }}년차 풀스택/백엔드 개발자</p>
          <!-- CONFIRM: 대표 확인 필요 -->
          <p><strong>현재</strong> · 하이파킹 MHP 책임연구원</p>
          <p><strong>관심</strong> · 감정 회복, 언어, 실험 기반 제품, 게임</p>
        </div>
        <div class="card profile-card">
          <h2 class="eyebrow">Links</h2>
          <ul class="link-list">
            <li><a href="https://github.com/amansman77" target="_blank" rel="noopener">GitHub · amansman77</a></li>
            <li><a href="https://yeti.tistory.com" target="_blank" rel="noopener">Tech &amp; 기록 블로그</a></li>
            <li><a href="https://www.linkedin.com/in/hosung-hwang-916046184/" target="_blank" rel="noopener">LinkedIn 프로필</a></li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="shipped" aria-labelledby="shipped-title">
      <div class="section-heading">
        <p class="eyebrow">2026 · Shipped</p>
        <h2 id="shipped-title">직접 만들어 스토어에 낸 것들</h2>
        <p>기획·개발·스토어 등록과 심사 대응까지 한 사람이 맡았습니다.</p>
      </div>
      <div class="gp-stack">
        <article class="gp gp-pf">
          <div class="gp-text">
            <p class="gp-badge">iOS App Store 판매 중 · v1.1.1</p>
            <div class="gp-title">
              <img class="gp-icon" src="assets/images/purrflow-icon.webp" alt="Purr Flow 아이콘" width="192" height="192" loading="lazy" decoding="async">
              <h3>Purr Flow<span>Cat Yarn Puzzle</span></h3>
            </div>
            <p class="gp-lead">고양이 실뭉치를 컨베이어에 올려 그림을 완성하는, 편안한 퍼즐 게임.</p>
            <ul class="gp-list">
              <li>150개 퍼즐 레벨</li>
              <li>완성한 그림을 카페 앨범에 모으고 다시 해 볼 수 있음</li>
              <li>오프라인 동작, 계정·광고·분석 SDK 없음, App Store 개인정보 항목 “수집된 데이터 없음”</li>
              <li>한국어·영어</li>
            </ul>
            <p><strong>플랫폼 현황</strong> · iOS(App Store) 판매 중 · Android는 Google Play 비공개 테스트 단계 · 웹 버전과 웹 게임 포털 입점 심사 진행.</p>
            <div>
              <h4>만든 방식</h4>
              <ul class="gp-chips">
                <li>Phaser 4</li><li>TypeScript</li><li>Vite</li><li>Capacitor 8(iOS/Android)</li><li>Vitest</li><li>Playwright e2e</li>
              </ul>
            </div>
            <p><strong>내가 맡은 일</strong> · 기획부터 개발, 스토어 등록·심사 대응, 출시 운영까지 전부.</p>
            <div class="gp-actions">
              <a class="gp-button" href="https://apps.apple.com/app/id6840313080" target="_blank" rel="noopener">App Store에서 보기 ↗</a>
              <a class="gp-link" href="https://purr-flow.pages.dev" target="_blank" rel="noopener">웹에서 해 보기 ↗</a>
            </div>
          </div>
          <div class="gp-phones" role="group" aria-label="Purr Flow 스크린샷">
            <img src="assets/images/purrflow-1.webp" alt="Purr Flow 한국어 스토어 화면: 첫 화면 소개" width="420" height="914" loading="lazy" decoding="async">
            <img src="assets/images/purrflow-2.webp" alt="Purr Flow 한국어 스토어 화면: 그림 완성 팝업과 편안한 퍼즐 150개 안내" width="420" height="914" loading="lazy" decoding="async">
            <img src="assets/images/purrflow-3.webp" alt="Purr Flow 한국어 스토어 화면: 완성한 그림을 모으는 앨범" width="420" height="914" loading="lazy" decoding="async">
          </div>
        </article>

        <article class="gp gp-pc">
          <div class="gp-text">
            <p class="gp-badge">iOS App Store 공개 · 2026.12</p>
            <div class="gp-title">
              <img class="gp-icon" src="assets/images/petalchain-icon.webp" alt="Petalchain 아이콘" width="192" height="192" loading="lazy" decoding="async">
              <h3>Petalchain<span>Bloom Chain</span></h3>
            </div>
            <p class="gp-lead">한 번의 터치로 빛 구슬에 연쇄 개화를 일으키는 잔잔한 캐주얼 아케이드.</p>
            <ul class="gp-list">
              <li>꾹 눌러 조준하면 시간이 느려지고, 손을 떼면 빛의 씨앗이 심어져 닿은 구슬이 차례로 꽃이 됨</li>
              <li>웨이브가 오르면 황금 구슬·위습·가시·소용돌이가 등장</li>
              <li>한 판 1~3분, 세로·가로 지원</li>
              <li>오프라인, 계정·광고·앱 내 구매 없음, 개인정보 항목 “수집된 데이터 없음”(iOS 1.0 기준)</li>
            </ul>
            <div>
              <h4>만든 방식</h4>
              <ul class="gp-chips">
                <li>TypeScript</li><li>Vite</li><li>Canvas 2D(그림은 코드로 그림, 외부 에셋 없음)</li><li>Web Audio 합성 사운드</li><li>Capacitor 8</li><li>Vitest</li><li>Playwright e2e</li>
              </ul>
            </div>
            <p><strong>내가 맡은 일</strong> · 기획·개발·스토어 등록 전부.</p>
            <div class="gp-actions">
              <a class="gp-button" href="https://apps.apple.com/app/id6843652082" target="_blank" rel="noopener">App Store에서 보기 ↗</a>
            </div>
          </div>
          <div class="gp-phones" role="group" aria-label="Petalchain 스크린샷">
            <img src="assets/images/petalchain-1.webp" alt="Petalchain 앱 스토어 스크린샷: 첫 화면" width="420" height="914" loading="lazy" decoding="async">
            <img src="assets/images/petalchain-2.webp" alt="Petalchain 앱 스토어 스크린샷: 구슬이 차례로 꽃이 되는 연쇄 장면" width="420" height="914" loading="lazy" decoding="async">
            <img src="assets/images/petalchain-3.webp" alt="Petalchain 앱 스토어 스크린샷: 게임 오버 결산 화면" width="420" height="914" loading="lazy" decoding="async">
          </div>
        </article>
      </div>
    </section>

    <section class="section" id="dandani" aria-labelledby="dandani-title">
      <div class="section-heading">
        <p class="eyebrow">대표 서비스</p>
        <h2 id="dandani-title">단단이 (Dandani) · 하루 한 문장 되새기기</h2>
      </div>
      <article class="card featured">
        <div class="product-card">
          <div class="product-heading">
            <img class="app-icon" src="assets/images/dandani-icon.webp" alt="단단이 아이콘" width="192" height="192" loading="lazy" decoding="async">
            <p class="badge">iOS App Store 판매 중 (v1.0.2) · v1.1.0 준비 중 · Android 비공개 테스트</p>
          </div>
          <p class="product-lead">매일 아침, 나에게 필요한 문장 하나를 정하고 다시 읽으며 마음의 중심을 돌보는 서비스.</p>
          <ol class="bullets">
            <li>문장을 고르거나 직접 씁니다.</li>
            <li>하루 한 번 되새기기를 남기면 그날이 <strong>누브</strong> 1개로 쌓입니다.</li>
            <li>같은 문장을 3일 연속 되새기면 <strong>작심삼일</strong> 엽서를 발행합니다.</li>
            <li>문장을 엽서로 만들어 간직하거나 이미지로 공유할 수 있습니다.</li>
          </ol>
          <p><strong>방향 전환</strong> · 처음(2025~2026 상반기)에는 30일 감정 회복 챌린지 서비스였고, 2026-08-28에 “하루 한 문장 되새기기”로 제품 방향을 바꿨습니다. App Store에 올라가 있는 v1.0.2는 전환 이전 버전이고, 전환한 버전(v1.1.0)은 출시 준비 중입니다.</p>
          <p><strong>개인정보</strong> · 2026-12 개인정보 처리방침 개정으로 앱·웹의 서드파티 분석 도구를 제거했습니다. IP는 저장하지 않고, 앱 안에서 “내 데이터 삭제”를 할 수 있으며, 사용 이벤트는 1년 보관 후 정리합니다.</p>
          <div>
            <h3 class="detail-label">만든 방식</h3>
            <ul class="chips">
              <li>React</li><li>Material UI</li><li>Capacitor</li><li>Cloudflare Workers + D1(서버리스)</li><li>자체 이벤트 수집</li>
            </ul>
          </div>
          <p><strong>내가 맡은 일</strong> · 기획·브랜드 톤·UX, 프런트엔드와 서버리스 백엔드 개발, 실험 설계·광고 집행·분석, 스토어 출시.</p>
          <div class="actions">
            <a class="button button-primary" href="https://dandani.yetimates.com/?utm_source=portfolio&amp;utm_medium=owned&amp;utm_campaign=portfolio_main" target="_blank" rel="noopener">단단이 열기 ↗</a>
            <a class="text-link" href="https://apps.apple.com/app/id6758011523" target="_blank" rel="noopener">App Store ↗</a>
            <a class="text-link" href="https://github.com/amansman77/dandani" target="_blank" rel="noopener">GitHub ↗</a>
          </div>
        </div>
        <img class="featured-shot" src="assets/images/dandani-1.webp" alt="단단이 웹 앱의 하루 한 문장 되새기기 첫 화면" width="420" height="909" loading="lazy" decoding="async">
      </article>

      <section class="experiments" id="experiments" aria-labelledby="experiments-title">
        <div class="section-heading">
          <h3 id="experiments-title">실험으로 만드는 비즈니스 · 다섯 번의 광고 실험</h3>
          <p>광고 효율이 아니라, <strong>밖에서 처음 온 사람이 첫 핵심 행동까지 가는지</strong>를 반복해서 검증했습니다. 다섯 번 합쳐 약 ₩15,400을 썼습니다.</p>
        </div>
        <div class="grid grid-three">
          <article class="card compact-card">
            <p class="eyebrow">v1 · 2025.09.24</p>
            <h4>챌린지 리텐션</h4>
            <p class="metrics">조회 340 · 방문 37 · 지출 ₩4,183</p>
            <p>광고일 DAU 최고 53 후 빠르게 하락했습니다. Day1은 6.3~7.1%였고, 리텐션 목표는 모두 미달했습니다.</p>
            <p>결론은 “루틴 서비스가 아니라 1일 체험 서비스”였다는 것입니다.</p>
          </article>
          <article class="card compact-card">
            <p class="eyebrow">v2 · 2025.11.25</p>
            <h4>7-Day Recovery Loop</h4>
            <p class="metrics">조회 278 · 방문 14 · 지출 ₩4,404</p>
            <p>Instagram CTR 5.03%로 반응은 좋았지만 챌린지 선택·완료·재방문은 목표 미달이었습니다(Day2 4.2%).</p>
            <p>가설을 기각했습니다. “공감만으로는 행동이 일어나지 않는다.”</p>
          </article>
          <article class="card compact-card">
            <p class="eyebrow">v3 · 2026.01.23</p>
            <h4>UX·감정 보상 검증</h4>
            <p class="metrics">조회 295 · 지출 ₩4,388</p>
            <p>신규 32명 중 챌린지 선택 1명, 완료 0명, 다른 날 재방문 0명이었습니다.</p>
            <p>당시 데이터에 UTM이 남지 않아 광고 유입을 정확히 분리할 수 없었습니다(참고 코호트). 이후 UTM을 서버 데이터에 저장하도록 정비했습니다.</p>
          </article>
          <article class="card compact-card">
            <p class="eyebrow">v4 · 2026.09.09~15</p>
            <h4>문장 되새기기 출시 광고</h4>
            <p class="metrics">조회 98 · 방문 8 · 지출 ₩818</p>
            <p>식별된 신규 13명 중 문장 작성은 0건이었습니다. 6.5초 스플래시를 줄여 봤지만 주된 원인이 아니었습니다.</p>
          </article>
          <article class="card compact-card">
            <h4 class="eyebrow">v5 · 2026.10.01~02</h4>
            <p class="metrics">조회 243 · 방문 2 · 지출 ₩1,626</p>
            <p>문장 작성은 0건이었습니다.</p>
          </article>
        </div>
        <div class="card summary">
          <h4>반복해서 보인 것</h4>
          <ol class="bullets">
            <li>광고는 사람을 데려옵니다(방문당 약 ₩102~315).</li>
            <li>막히는 곳은 늘 도착 직후, 첫 선택 경험입니다.</li>
            <li>그래서 다음 광고의 성공 기준을 클릭에서 <strong>첫 핵심 행동을 한 비율(Activation)</strong>로 바꿨습니다.</li>
          </ol>
          <p>2026-10-01 기준 문장을 작성한 34명 중 21명(61.8%)이 한 번 이상, 17명(50%)이 이틀 이상 되새겼습니다. 표본이 작고 테스트·봇 트래픽이 섞여 있을 수 있습니다.</p>
          <p>제품 버전마다 Activation 정의가 달라 v1~v3와 v4~v5의 전환율을 직접 비교하지 않습니다.</p>
        </div>
      </section>
    </section>

    <section class="section" id="building" aria-labelledby="building-title">
      <div class="section-heading">
        <p class="eyebrow">Now</p>
        <h2 id="building-title">지금 키우는 것</h2>
      </div>
      <div class="grid grid-two">
        <article class="card compact-card wide">
          <h3>크몽 서비스 · 소형 사이트 점검·정리·관리 7종</h3>
          <p>크몽에서 판매 중인 서비스입니다. 전 과정을 서면(크몽 메시지)으로 진행하고, 수정·작성 초안과 리포트 문장은 AI 도구로 작성한 뒤 직접 확인해서 전달합니다.</p>
          <ul class="link-list columns">
            <li><a href="https://kmong.com/gig/893368" target="_blank" rel="noopener">홈페이지 문구 수정/이미지 수정 한 곳부터 ↗</a></li>
            <li><a href="https://kmong.com/gig/886995" target="_blank" rel="noopener">소형 홈페이지 월 관리 - 가동 감시+월 리포트 ↗</a></li>
            <li><a href="https://kmong.com/gig/704029" target="_blank" rel="noopener">제품 출시용 반응형 랜딩페이지 제작 ↗</a></li>
            <li><a href="https://kmong.com/gig/870765" target="_blank" rel="noopener">주문 CSV 통합 및 중복과 누락 정리 ↗</a></li>
            <li><a href="https://kmong.com/gig/900677" target="_blank" rel="noopener">엑셀/구글시트 표 정리 - 중복 제거와 열 분리 ↗</a></li>
            <li><a href="https://kmong.com/gig/900687" target="_blank" rel="noopener">구글 GA4/서치콘솔 설치 가이드와 작동 확인 ↗</a></li>
            <li><a href="https://kmong.com/gig/900707" target="_blank" rel="noopener">홈페이지 웹 접근성 점검 리포트(인증 대행 아님) ↗</a></li>
          </ul>
        </article>
        <article class="card compact-card">
          <h3>site-care · 소형 사이트 월 관리 도구</h3>
          <p>크몽 “소형 사이트 월 관리” 서비스를 위한 가동·만료 감시 도구입니다. 5분마다 사이트 응답을 점검하고 SSL·도메인 만료일을 매일 확인합니다. 장애나 만료 임박 시 알림을 보내고, 월간 HTML 리포트를 생성합니다.</p>
          <p>현재 자체 시험 사이트 6개로 운영하며 점검 중입니다.</p>
          <ul class="chips"><li>Cloudflare Workers + D1(TypeScript)</li></ul>
        </article>
        <article class="card compact-card">
          <h3>Apify Actors · 데이터·웹 점검 도구 5종</h3>
          <p>Apify Store에 게시한 Actor입니다.</p>
          <ul class="link-list">
            <li><a href="https://apify.com/yetimates/bulk-url-status-checker" target="_blank" rel="noopener">Bulk URL Status Checker</a></li>
            <li><a href="https://apify.com/yetimates/bulk-lighthouse-audit" target="_blank" rel="noopener">Bulk Page Speed Audit (Lighthouse)</a></li>
            <li><a href="https://apify.com/yetimates/dataset-merge-dedup" target="_blank" rel="noopener">Merge &amp; Dedup Datasets</a></li>
            <li><a href="https://apify.com/yetimates/form-d-funding-feed" target="_blank" rel="noopener">Form D Filings Feed</a></li>
            <li><a href="https://apify.com/yetimates/us-business-filings-feed" target="_blank" rel="noopener">US Business Filings Feed</a></li>
          </ul>
          <ul class="chips"><li>Node.js</li><li>TypeScript</li><li>Apify SDK</li></ul>
        </article>
      </div>
    </section>

    <section class="section" id="running" aria-labelledby="running-title">
      <div class="section-heading">
        <p class="eyebrow">Running</p>
        <h2 id="running-title">만들어서 운영 중인 것들</h2>
      </div>
      <div class="grid grid-three">
        <article class="card compact-card">
          <h3>곳간지기 (Gokkan Keeper)</h3>
          <p>흩어진 계좌를 목적 단위의 “곳간”으로 묶어 자산 구조를 기록하고 이해할 수 있도록 돕는 도구입니다. 거래를 권하거나 매매 신호를 주거나 수익을 약속하지 않는다는 원칙을 지킵니다.</p>
          <ul class="chips"><li>React</li><li>Cloudflare Workers(Hono)</li><li>D1</li></ul>
          <div><a class="text-link" href="https://gokkan-keeper.yetimates.com" target="_blank" rel="noopener">열기 ↗</a></div>
        </article>
        <article class="card compact-card">
          <h3>벗 (Buddy) · 감정 회복 AI 말벗</h3>
          <p>나의 말과 감정을 기록하고 그 기록을 바탕으로 반응하는 한국어 중심 말벗 서비스입니다. 단단이·시간의 봉투·뜨읏용 대화 처리기를 담은 서버리스 API로 만들었습니다.</p>
          <ul class="chips"><li>Cloudflare Workers</li><li>JavaScript</li><li>KV</li><li>LLM API</li></ul>
          <div><a class="text-link" href="https://buddy.yetimates.com/" target="_blank" rel="noopener">열기 ↗</a></div>
        </article>
        <article class="card compact-card">
          <h3>꿈에서 만난 그리움 한조각 · 웹툰 리더</h3>
          <p>꿈속 시장에서 다시 만난 할머니와 손녀의 마지막 장보기를 68컷으로 읽는 감성 판타지 단편 웹툰의 웹 리더입니다. 배경음악과 함께 읽도록 오디오 Range 요청까지 직접 처리했습니다.</p>
          <ul class="chips"><li>HTML/CSS/JS</li><li>Cloudflare Workers</li></ul>
          <div><a class="text-link" href="https://webtoon.yetimates.com/" target="_blank" rel="noopener">열기 ↗</a></div>
        </article>
        <article class="card compact-card">
          <h3>Grovia (그로비아) · 그로스 진단 서비스 사이트</h3>
          <p>유입부터 가입, 첫 사용까지의 데이터를 연결해 성장을 막는 지점을 알려 주는 2주 그로스 진단과 맞춤 대시보드를 소개하고, 신청을 접수하는 사이트입니다.</p>
          <ul class="chips"><li>Cloudflare Workers</li><li>D1</li><li>정적 페이지</li></ul>
          <div><a class="text-link" href="https://grovia.yetimates.com/" target="_blank" rel="noopener">열기 ↗</a></div>
        </article>
        <article class="card compact-card">
          <h3>뜨읏 (Tteut) · 살아낸 뜻을 나누는 플랫폼</h3>
          <p>사전적 의미 옆에, 사람들이 실제 삶에서 그 단어를 어떻게 이해하고 살아냈는지를 기록하고 나누는 플랫폼입니다. 사전 정의는 국립국어원 표준국어대사전에서 가져옵니다.</p>
          <ul class="chips"><li>Next.js</li><li>React</li><li>Cloudflare Workers</li><li>D1</li><li>Tailwind CSS</li></ul>
          <div><a class="text-link" href="https://tteut.yetimates.com/" target="_blank" rel="noopener">열기 ↗</a></div>
        </article>
      </div>
    </section>

    <section class="section" id="how" aria-labelledby="how-title">
      <div class="section-heading">
        <p class="eyebrow">How I work</p>
        <h2 id="how-title">AI 에이전트 팀과 로컬 AI 스튜디오로 운영하는 1인 스튜디오</h2>
      </div>
      <div class="card work-method">
        <h3>에이전트 팀</h3>
        <p>yetimates는 제가 혼자 운영하는 스튜디오지만, 기획·기술·출시·운영으로 역할을 나눈 AI 에이전트 팀과 함께 일합니다. 방향과 우선순위, 스토어 제출·배포·공개처럼 되돌리기 어려운 결정은 제가 승인합니다. 에이전트는 구현·검증·점검을 맡고 결과를 문서와 테스트로 남깁니다. “수집 데이터 없음”과 같은 앱별 개인정보·데이터 약속도 코드 변경 후에 지킬 수 있도록 검증합니다.</p>
        <ol class="flow" aria-label="일하는 흐름">
          <li><strong>사람 승인</strong><span>방향·우선순위, 제출·배포·공개</span></li>
          <li><strong>에이전트 팀</strong><span>구현·검증·점검</span></li>
          <li><strong>기록</strong><span>배포 대장·마감 대장·테스트</span></li>
        </ol>
        <p><strong>역할</strong> · 기술 총괄 · 서비스 사업 · 게임 기획 · 게임 출시 · 제품 담당 · 운영·관리 · 세무·법무 조사</p>
        <p>모든 팀이 같은 문서를 기준으로 움직입니다. 배포 대장(앱·채널·버전별 상태), 마감일·리스크 대장, 제품 단계표(집중·유지·동결·종료), 검토 문서 폴더를 저장소 밖 공용 폴더에 두고, 끝난 작업은 각 저장소의 main에 올립니다.</p>
      </div>

      <div class="section-heading sub">
        <p class="eyebrow">Local AI Studio</p>
        <h3 class="sub-title">Mac Studio에서 돌리는 로컬 AI 플랫폼</h3>
        <p>음성 전사, 이미지·영상 생성, 도구 실행 에이전트, 이를 한 화면에서 보는 관제 대시보드를 하나의 모노레포(AI Platform Suite)로 묶어 Apple Silicon Mac Studio(M2 Max, 64GB)에서 직접 운영하며 모델을 비교·실험합니다.</p>
      </div>
      <div class="grid grid-three">
        <article class="card compact-card">
          <h3>STT · 음성 전사와 정확도 평가</h3>
          <p>서버 없이 직접 실행하는 CLI입니다. 음성 구간 검출 → 전사 → 화자 분리를 거쳐 JSON·Markdown·SRT·VTT로 내보내고, 전사 정확도(CER·DER)를 평가하는 명령을 함께 제공합니다. Apple Silicon의 Metal 가속을 씁니다.</p>
          <ul class="chips"><li>Python</li><li>Qwen3-ASR</li><li>FunASR</li><li>MPS</li></ul>
        </article>
        <article class="card compact-card">
          <h3>GenAI · 이미지·영상 생성 파이프라인</h3>
          <p>ComfyUI 기반 이미지 생성(FLUX, SDXL)과 Wan2.1 14B 4-step 기반 480p 영상 생성을 로컬에서 돌립니다. 모델별 결과를 같은 프롬프트로 비교한 실험 리포트를 남깁니다.</p>
          <ul class="chips"><li>ComfyUI</li><li>FLUX</li><li>Wan2.1</li><li>PyTorch MPS</li><li>MLX</li></ul>
        </article>
        <article class="card compact-card">
          <h3>Agent · 로컬 도구 실행 에이전트</h3>
          <p>Ollama로 띄운 Qwen3.8 27B 모델이 샌드박스 안에서 도구 7종(파일 탐색, 텍스트 검색, 읽기 전용 Git 검사, SQLite 장기 메모리, 초안 작성 등)을 스스로 호출해 작업합니다.</p>
          <ul class="chips"><li>Ollama</li><li>Qwen</li><li>SQLite</li></ul>
        </article>
        <article class="card compact-card">
          <h3>Backoffice · 통합 관제 대시보드</h3>
          <p>STT 검수, 생성 갤러리, ComfyUI 생성기, 로컬 에이전트 모니터링, 상용 LLM 비교, 연구 리포트를 한 웹 UI에서 봅니다. 외부 웹 프레임워크 없이 Python 표준 라이브러리 HTTP 서버와 바닐라 JS로 만들었고, macOS 백그라운드 서비스로 상시 가동합니다.</p>
          <ul class="chips"><li>Python 3.13</li><li>Vanilla JS</li></ul>
        </article>
        <article class="card compact-card">
          <h3>모델 비교·실험 리포트</h3>
          <p>로컬 에이전트 하네스 비교, 한글 문구 정확도 같은 실측 결과를 리포트로 남깁니다. 예를 들어 FLUX 3 Klein은 비교한 3개 모델 중 유일하게 한글 문구를 정확히 그렸고, 상용 LLM은 작업 난이도별로 나눠 쓰는 라우팅 가이드(80:15:5)로 정리했습니다.</p>
          <ul class="chips"><li>실측 리포트</li><li>Value Gate 15문항</li></ul>
        </article>
        <article class="card compact-card">
          <h3>코드 품질</h3>
          <p>모노레포 전체를 Ruff(린트·포맷), Mypy(타입 검사), Pytest(단위 테스트 45종)로 한 번에 점검하는 스크립트를 두고, 푸시와 PR마다 GitHub Actions CI로 자동 검증합니다.</p>
          <ul class="chips"><li>Ruff</li><li>Mypy</li><li>Pytest</li><li>GitHub Actions</li></ul>
        </article>
      </div>
    </section>

    <section class="section" id="past" aria-labelledby="past-title">
      <div class="section-heading">
        <p class="eyebrow">Related Projects</p>
        <h2 id="past-title">사이트·서비스 설계 샘플</h2>
      </div>
      <div class="grid grid-two">
        <article class="card archive-card">
          <div class="archive-heading">
            <h3>
              Mindful Motion · 프리미엄 요가 스튜디오 웹사이트
            </h3>
            <span class="badge">
              Branding · 예약
            </span>
          </div>
          <div class="chips">
            <span class="chip">Branding</span>
            <span class="chip">예약</span>
            <span class="chip">Tailwind</span>
            <span class="chip">UI/UX</span>
          </div>
          <p>
            오프라인 요가 스튜디오의 브랜드 이미지를 온라인으로 옮기고, 예약/문의까지 한 번에 연결되는
            브랜딩 웹사이트를 설계했습니다.
          </p>
          <ul>
            <li>· Tailwind 기반 디자인 시스템 · 반응형 웹 구현</li>
            <li>· 예약 폼 → Discord Webhook 연동으로 실시간 알림</li>
            <li>· 향후 다른 오프라인 비즈니스에도 재사용 가능한 템플릿 구조</li>
          </ul>
          <a href="https://yoga-class.yetimates.com/" target="_blank" rel="noopener" class="text-link">
            사이트 열기 ↗
          </a>
        </article>

        <article class="card archive-card">
          <div class="archive-heading">
            <h3>
              Church Site · 교회 커뮤니티 웹사이트
            </h3>
            <span class="badge">
              커뮤니티 · 정보 구조
            </span>
          </div>
          <div class="chips">
            <span class="chip">커뮤니티</span>
            <span class="chip">정보 구조 설계</span>
            <span class="chip">Cloudflare Pages</span>
          </div>
          <p>
            다양한 연령대가 사용하는 교회 웹사이트를, "정보 접근성을 최우선"으로 보는 관점에서 설계했습니다.
          </p>
          <ul>
            <li>· 예배 시간, 설교 아카이브, 공지, 새가족 등록 플로우 설계</li>
            <li>· 고연령층도 읽기 쉬운 타이포/레이아웃 적용</li>
            <li>· Cloudflare Pages 기반 정적 배포 · 빠른 로딩 속도</li>
          </ul>
          <a href="https://church-site-sample.yetimates.com/" target="_blank" rel="noopener" class="text-link">
            사이트 열기 ↗
          </a>
        </article>

        <article class="card archive-card">
          <div class="archive-heading">
            <h3>
              JAYURO · 교육/강사 매칭 플랫폼(MVP)
            </h3>
            <span class="badge">
              Serverless · Matching
            </span>
          </div>
          <div class="chips">
            <span class="chip">Serverless</span>
            <span class="chip">Matching</span>
            <span class="chip">BFF</span>
            <span class="chip">Flutter Web/App</span>
          </div>
          <p>
            유학·입시·이민 아카데미를 연결하는 교육 매칭 플랫폼으로, MAU 100k를 목표로 한 엣지 기반 아키텍처를 설계했습니다.
          </p>
          <ul>
            <li>· Cloudflare Workers + RDS MySQL + Hyperdrive 기반 BFF 설계</li>
            <li>· Flutter Web/App + React Admin으로 멀티 클라이언트 대응</li>
            <li>· ADR, ERD, API Spec 등 문서 중심의 협업 구조 구축</li>
          </ul>
          <div class="link-list">
            <a href="https://jayuro-app.pages.dev/" target="_blank" rel="noopener" class="text-link">
              사용자 Web 앱 ↗
            </a>
            <a href="https://jayuro-admin.pages.dev/" target="_blank" rel="noopener" class="text-link">
              Admin 대시보드 ↗
            </a>
          </div>
        </article>

        <article class="card archive-card">
          <div class="archive-heading">
            <h3>
              Shop Mate · 영수증 관리 서버리스 웹앱
            </h3>
            <span class="badge">
              OCR · Data Pipeline
            </span>
          </div>
          <div class="chips">
            <span class="chip">OCR</span>
            <span class="chip">Data Pipeline</span>
            <span class="chip">Cloudflare Workers</span>
            <span class="chip">Edge</span>
          </div>
          <p>
            영수증 이미지를 업로드하면, 클라이언트 OCR과 서버 파싱으로 구조화된 지출 데이터로 변환하는 웹앱입니다.
          </p>
          <ul>
            <li>· Tesseract.js 기반 클라이언트 OCR + Cloudflare Workers API</li>
            <li>· 이마트/트레이더스 등 다양한 영수증 포맷 파서 설계</li>
            <li>· D1 + R2 기반 완전 서버리스 데이터 파이프라인 구축</li>
          </ul>
          <a href="https://shop.yetimates.com/" target="_blank" rel="noopener" class="text-link">
            사이트 열기 ↗
          </a>
        </article>
      </div>
    </section>

    <!-- CONFIRM: 경력 사항 대표 확인 필요 -->
    <section class="section" id="career" aria-labelledby="career-title">
      <div class="section-heading">
        <p class="eyebrow">ENGINEERING SYSTEMS</p>
        <h2 id="career-title">현업에서 직접 설계·운영해 본 핵심 시스템들</h2>
        <p>
          사이드 프로젝트 외에도, 실제 서비스 환경에서
          <strong>대규모 트래픽과 인프라를 다뤄본 경험</strong>을
          짧게 정리했습니다. "어디까지 맡길 수 있는 사람인지"를
          시스템 관점에서 보여주고자 했습니다.
        </p>
      </div>
      <div class="grid grid-two">
        <article class="card archive-card">
          <div>
            <div class="archive-heading">
              <h3>
                Cyworld Reboot · 소셜 네트워크 백엔드
              </h3>
              <span class="badge">
                FXGear · 2021–2023
              </span>
            </div>
            <div class="chips">
              <span class="chip">High-Traffic</span>
              <span class="chip">Spring Boot</span>
              <span class="chip">JPA</span>
              <span class="chip">Kafka</span>
              <span class="chip">CI/CD</span>
            </div>
            <p>
              싸이월드 리부트 프로젝트의 백엔드 파트로 합류해,
              회원·인증·결제·도토리·발송 등의 코어 도메인과 인프라를 설계·운영했습니다.
            </p>

            <dl>
              <div>
                <dt>역할</dt>
                <dd>백엔드 개발자 → 파트 리더</dd>
              </div>
              <div>
                <dt>Stack</dt>
                <dd>Spring Boot · JPA · MySQL · Kafka · Jenkins</dd>
              </div>
              <div>
                <dt>규모</dt>
                <dd>회원 500만명, 푸시 200만건/6시간 처리</dd>
              </div>
            </dl>

            <ul>
              <li>· 인증/회원/결제/도토리/발송 등 <span class="emphasis">핵심 도메인 모듈 설계·구현</span></li>
              <li>· CI/CD 파이프라인, APM 연동 등 <span class="emphasis">운영 편의 인프라</span> 구축</li>
              <li>· 파트 리더로서 일정·이슈 관리 및 코드리뷰/도메인 리뷰 문화 정착</li>
            </ul>
          </div>
        </article>

        <article class="card archive-card">
          <div>
            <div class="archive-heading">
              <h3>
                AI Platform Suite · DataLake · Edge · MLOps
              </h3>
              <span class="badge">
                지어소프트 · 엔키스 · 2020–2021
              </span>
            </div>
            <div class="chips">
              <span class="chip">Kubernetes</span>
              <span class="chip">DataLake</span>
              <span class="chip">Edge AI</span>
              <span class="chip">Kafka</span>
              <span class="chip">Triton</span>
            </div>
            <p>
              자율주행·이미지·센서 데이터를 수집·저장·학습·추론까지 연결하는
              AI 플랫폼 전반을 설계·구현한 경험입니다.
            </p>

            <dl>
              <div>
                <dt>역할</dt>
                <dd>플랫폼 엔지니어 · 설계/개발 리드</dd>
              </div>
              <div>
                <dt>Stack</dt>
                <dd>Kubernetes · Kafka · MongoDB · PostgreSQL · Triton</dd>
              </div>
              <div>
                <dt>범위</dt>
                <dd>DataLake · Edge AI · MLOps · 인프라 클러스터</dd>
              </div>
            </dl>

            <ul>
              <li>· Spring Boot + Vue 기반 <span class="emphasis">DataLake 관리 서비스</span> 개발</li>
              <li>· K8s + Rook-Ceph + Kafka 기반 <span class="emphasis">고가용 데이터 파이프라인</span> 구성</li>
              <li>· Triton 기반 추론 환경과 Edge(K3s, Jetson) 운영 구조 설계</li>
            </ul>
          </div>
        </article>

        <article class="card archive-card">
          <div>
            <div class="archive-heading">
              <h3>
                Smart Factory · 실시간 AI 추론 플랫폼
              </h3>
              <span class="badge">
                엠아이큐브솔루션 · 2019–2020
              </span>
            </div>
            <div class="chips">
              <span class="chip">Streaming</span>
              <span class="chip">K8s</span>
              <span class="chip">Django</span>
              <span class="chip">MongoDB</span>
              <span class="chip">실시간 처리</span>
            </div>
            <p>
              공장 센서 데이터를 실시간으로 수집·분석하고,
              이상 징후를 탐지하는 AI 추론 운영 환경을 PoC부터 구축했습니다.
            </p>

            <dl>
              <div>
                <dt>역할</dt>
                <dd>플랫폼 설계 · 백엔드/데이터 파이프라인 개발</dd>
              </div>
              <div>
                <dt>Stack</dt>
                <dd>Kubernetes · Kafka · Spring Boot · Django · MongoDB</dd>
              </div>
              <div>
                <dt>기능</dt>
                <dd>센서 수집 · 모델추론 · 알람 · 관리자 웹</dd>
              </div>
            </dl>

            <ul>
              <li>· AI 추론 파이프라인(수집→저장→모델→알람) <span class="emphasis">엔드투엔드 설계</span></li>
              <li>· Kubernetes + Kafka 기반 <span class="emphasis">MSA 지향 구조</span> 도입</li>
              <li>· 성능/부하 테스트를 통해 실시간 추론 처리 한계 검증</li>
            </ul>
          </div>
        </article>

        <article class="card archive-card">
          <div>
            <div class="archive-heading">
              <h3>
                Marketing &amp; Messaging · 고트래픽 플랫폼
              </h3>
              <span class="badge">
                인라이플 · 2018–2019
              </span>
            </div>
            <div class="chips">
              <span class="chip">L4/L7</span>
              <span class="chip">Redis</span>
              <span class="chip">MariaDB</span>
              <span class="chip">ELK</span>
              <span class="chip">Zabbix</span>
            </div>
            <p>
              L4/L7, Redis, Chat, Push, MariaDB 기반으로
              다수의 앱·웹을 동시에 지원하는 마케팅 플랫폼을 설계·운영했습니다.
            </p>

            <dl>
              <div>
                <dt>역할</dt>
                <dd>서버 파트장 · 시스템 아키텍트</dd>
              </div>
              <div>
                <dt>Stack</dt>
                <dd>Spring Boot · Redis · MariaDB · ELK · Zabbix</dd>
              </div>
              <div>
                <dt>포커스</dt>
                <dd>Failover · Scale-out · 모니터링 · CI/CD</dd>
              </div>
            </dl>

            <ul>
              <li>· L4/L7 + Redis + API 서버 구조로 <span class="emphasis">고가용 아키텍처</span> 설계</li>
              <li>· Zabbix + ELK로 서버·JVM·API 성능 모니터링 환경 도입</li>
              <li>· Jenkins + Git-flow 도입으로 배포 자동화 및 팀 개발 프로세스 개선</li>
            </ul>
          </div>
        </article>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <span>© {{ 'now' | date: '%Y' }} Hosung Hwang. All rights reserved.</span>
      <span>Static HTML &amp; CSS.</span>
    </div>
  </footer>
</body>
</html>
{:/nomarkdown}
