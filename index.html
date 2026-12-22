<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#ffffff" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="모바일 신분증" />
  <meta property="og:type" content="website" />
  <meta property="og:title" content="모바일 신분증" />
  <meta property="og:description" content="대한민국 정부 공식 인증 모바일 신분증" />
  <meta name="twitter:card" content="summary" />
  <meta name="twitter:title" content="모바일 신분증" />
  <meta id="ogImageMeta" property="og:image" content="" />
  <meta id="twitterImageMeta" name="twitter:image" content="" />
  <title>모바일 신분증</title>

  <link id="faviconLink" rel="icon" type="image/png" href="" />
  <link id="appleTouchIconLink" rel="apple-touch-icon" sizes="180x180" href="" />
  <link id="pwaManifestLink" rel="manifest" href="" />

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+KR:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg-page: #ffffff;
      --bg-verify: #eef3fa;
      --ink-primary: #111111;
      --ink-secondary: #4b5563;
      --ink-body: #222222;
      --gov-blue: #1652d8;
      --progress-track: #e6e8ec;
      --border-subtle: #e5e7eb;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
      -webkit-user-select: none;
      -moz-user-select: none;
      -ms-user-select: none;
      user-select: none;
      -webkit-touch-callout: none;
    }

    input, textarea {
      -webkit-user-select: text;
      user-select: text;
    }

    html, body {
      min-height: 100%;
      font-family: 'Noto Sans KR', 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-page);
      color: var(--ink-primary);
      overflow-x: hidden;
    }

    body.capture-shielded .screen,
    body.capture-shielded .modal-backdrop {
      filter: blur(18px) brightness(0.88);
      transition: filter 0.08s ease;
    }

    .capture-guard-overlay {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 9999;
      background: rgba(15, 23, 42, 0.78);
      backdrop-filter: blur(14px);
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .capture-guard-overlay.active { display: flex; }

    .capture-guard-card {
      width: 100%;
      max-width: 340px;
      background: #ffffff;
      border-radius: 20px;
      padding: 24px 20px;
      text-align: center;
      box-shadow: 0 20px 44px rgba(0, 0, 0, 0.28);
    }

    .capture-guard-badge {
      display: inline-block;
      font-size: 12px;
      font-weight: 800;
      color: #d62828;
      background: #fee2e2;
      padding: 4px 10px;
      border-radius: 9999px;
      margin-bottom: 10px;
    }

    .capture-guard-title {
      font-size: 18px;
      font-weight: 800;
      color: #111827;
      margin-bottom: 8px;
    }

    .capture-guard-desc {
      font-size: 13.5px;
      line-height: 1.5;
      color: #4b5563;
      margin-bottom: 16px;
    }

    .capture-guard-btn {
      width: 100%;
      height: 42px;
      border: none;
      border-radius: 10px;
      background: #1652d8;
      color: #ffffff;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }

    .screen { display: none; width: 100%; min-height: 100vh; }
    .screen.active { display: flex; flex-direction: column; align-items: center; }

    #idScreen {
      background: linear-gradient(180deg, #f3f5f8 0%, #eef1f5 100%);
      padding: 20px 14px 36px;
    }

    .mobile-shell {
      width: 100%;
      max-width: 430px;
      background-color: var(--bg-page);
      border: 1px solid #e2e7ef;
      border-radius: 26px;
      padding: 16px 18px 22px;
      box-shadow: 0 14px 34px rgba(15, 23, 42, 0.08), 0 2px 8px rgba(15, 23, 42, 0.04);
    }

    .gov-badge-row {
      display: inline-flex;
      align-items: center;
      justify-content: flex-start;
      gap: 7px;
      margin: 2px 0 14px;
      padding: 5px 12px 5px 9px;
      border-radius: 9999px;
      background-color: #eef3f8;
      color: #1d4fa3;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1;
      white-space: nowrap;
    }

    .gov-badge-emblem { width: 18px; height: 18px; flex-shrink: 0; display: block; }

    .top-header {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 44px;
      margin-bottom: 14px;
    }

    .top-title { font-size: 18px; font-weight: 700; color: var(--ink-primary); letter-spacing: -0.02em; }

    .hamburger-btn {
      position: absolute;
      right: 0;
      top: 50%;
      transform: translateY(-50%);
      width: 38px;
      height: 38px;
      border: none;
      border-radius: 8px;
      background: transparent;
      color: var(--ink-primary);
      font-size: 20px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }

    .portrait-wrap { display: flex; justify-content: center; margin-bottom: 22px; }

    .portrait-card {
      width: 140px;
      height: 175px;
      border-radius: 14px;
      overflow: hidden;
      background-color: #dce3ee;
      border: 1px solid #e2e8f0;
      cursor: pointer;
    }

    .portrait-card img, .portrait-card svg {
      width: 100%; height: 100%; object-fit: cover; object-position: center top; display: block;
    }

    #portraitFileInput { display: none; }

    .profile-qr-row {
      display: grid;
      grid-template-columns: 1fr 124px;
      gap: 12px;
      align-items: start;
      margin-bottom: 20px;
    }

    .profile-name { font-size: 22px; font-weight: 800; color: var(--ink-primary); line-height: 1.25; margin-bottom: 6px; }
    .profile-birth { font-size: 15px; font-weight: 800; color: #1a56bd; line-height: 1.35; margin-bottom: 6px; }
    .profile-address { font-size: 13.5px; color: var(--ink-secondary); line-height: 1.45; word-break: keep-all; }

    .qr-box {
      width: 124px; height: 124px; aspect-ratio: 1 / 1;
      background-color: #ffffff; border: 1px solid #e5e7eb; padding: 4px;
      display: flex; align-items: center; justify-content: center; border-radius: 6px;
    }

    .qr-box canvas { width: 100%; height: 100%; display: block; image-rendering: pixelated; }

    .timer-track { width: 100%; height: 6px; background-color: var(--progress-track); border-radius: 9999px; overflow: hidden; margin-bottom: 12px; }
    .timer-fill { width: 100%; height: 100%; border-radius: 9999px; background: linear-gradient(90deg, #2b6be6 0%, #1a56bd 100%); transition: width 0.85s linear; }

    .timer-center-group { text-align: center; margin-bottom: 20px; }
    .timer-label { text-align: center; font-size: 15px; font-weight: 700; color: #1a56bd; margin-bottom: 6px; cursor: pointer; }
    .timer-seconds-red { color: #d62828; font-weight: 700; }
    .scan-guide-text, .live-clock-text { font-size: 13.5px; font-weight: 500; line-height: 1.45; color: #6b7280; font-variant-numeric: tabular-nums; }

    .detail-rows { display: flex; flex-direction: column; gap: 9px; font-size: 15px; line-height: 1.45; color: var(--ink-body); margin-bottom: 20px; }
    .detail-rows.hidden { display: none; }
    .detail-item { display: flex; align-items: baseline; gap: 6px; flex-wrap: wrap; }
    .detail-label { color: var(--ink-secondary); font-weight: 500; }
    .detail-value { color: var(--ink-primary); font-weight: 500; }
    .detail-value-rrn { color: #1a56bd; font-weight: 800; }

    .detail-toggle-btn {
      width: 100%; height: 50px; border: none; border-radius: 12px;
      background-color: #2349d4; color: #ffffff; font-size: 16px; font-weight: 700; cursor: pointer;
    }

    .legal-notice { margin-top: 16px; text-align: center; font-size: 11.5px; font-weight: 500; line-height: 1.5; color: #6b7280; }

    .modal-backdrop {
      display: none; position: fixed; inset: 0; z-index: 1000;
      background-color: rgba(15, 23, 42, 0.48); align-items: center; justify-content: center; padding: 18px;
    }
    .modal-backdrop.open { display: flex; }
    .modal-card {
      width: 100%; max-width: 400px; max-height: 88vh; overflow-y: auto;
      background-color: #ffffff; border-radius: 18px; padding: 20px;
    }
    .modal-head { display: flex; align-items: center; justify-content: space-between; padding-bottom: 12px; border-bottom: 1px solid var(--border-subtle); margin-bottom: 16px; }
    .modal-title { font-size: 17px; font-weight: 800; }
    .modal-close { width: 32px; height: 32px; border: none; border-radius: 8px; background-color: #f3f4f6; font-size: 18px; font-weight: 700; cursor: pointer; }
    .field-group { margin-bottom: 12px; }
    .field-label { display: block; font-size: 12.5px; font-weight: 700; color: #374151; margin-bottom: 5px; }
    .field-input { width: 100%; height: 40px; padding: 0 11px; border: 1px solid #d1d5db; border-radius: 8px; font-size: 14px; }
    .photo-actions { display: flex; align-items: center; gap: 10px; }
    .photo-pick-btn { padding: 8px 12px; border-radius: 8px; border: 1px solid #d1d5db; background-color: #f9fafb; font-size: 13px; font-weight: 600; cursor: pointer; }
    .photo-reset-btn { padding: 8px 10px; border: none; background: transparent; color: #6b7280; font-size: 12.5px; font-weight: 600; cursor: pointer; }
    .modal-footer-actions { display: flex; gap: 10px; margin-top: 18px; }
    .btn-cancel { flex: 1; height: 44px; border: 1px solid #d1d5db; border-radius: 10px; background-color: #ffffff; font-size: 14.5px; font-weight: 700; cursor: pointer; }
    .btn-save { flex: 1.4; height: 44px; border: none; border-radius: 10px; background-color: #2349d4; color: #ffffff; font-size: 14.5px; font-weight: 700; cursor: pointer; }

    #verifyScreen {
      background: linear-gradient(180deg, #eff4fb 0%, #e7eef8 100%);
      justify-content: center;
      padding: 28px 18px 36px;
    }

    .verify-card {
      width: 100%; max-width: 392px; background-color: #ffffff; border-radius: 28px;
      padding: 36px 24px 28px; box-shadow: 0 18px 42px rgba(20, 48, 98, 0.08); text-align: center;
    }

    .verify-icon-circle {
      width: 78px; height: 78px; border-radius: 9999px; background-color: #e4edf9;
      display: inline-flex; align-items: center; justify-content: center; margin-bottom: 22px;
    }
    .verify-icon-circle.expired { background-color: #fee2e2; }
    .verify-heading { font-size: 27px; font-weight: 800; color: #1652d8; margin-bottom: 10px; }
    .verify-heading.expired { color: #d62828; }
    .verify-sub { font-size: 14.5px; font-weight: 500; color: #525866; margin-bottom: 24px; }
    .verify-summary { border: 1px solid #d7e2f2; border-radius: 18px; padding: 6px 18px; margin-bottom: 24px; }
    .verify-line { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 15px 0; border-bottom: 1px solid #eef2f7; font-size: 14.5px; }
    .verify-line:last-child { border-bottom: none; }
    .verify-line-label { color: #6b7280; font-weight: 500; }
    .verify-line-val { color: #1f2937; font-weight: 700; font-variant-numeric: tabular-nums; }
    .verify-line-val.ok { color: #1652d8; font-weight: 800; }
    .verify-line-val.expired { color: #d62828; font-weight: 800; }
    .verify-time-btn { display: inline-flex; align-items: center; gap: 6px; border: none; background: transparent; color: inherit; font: inherit; font-weight: 700; cursor: pointer; }
    .verify-time-badge { font-size: 11px; font-weight: 700; color: #1652d8; background-color: #ebf2fe; padding: 2px 6px; border-radius: 9999px; }
    .verify-back-btn { width: 100%; height: 44px; border: none; border-radius: 12px; background-color: #1652d8; color: #ffffff; font-size: 14px; font-weight: 700; cursor: pointer; }

    @media print {
      body * { display: none !important; }
      body::after { content: "화면 캡처 및 인쇄가 제한된 화면입니다."; display: block !important; padding: 40px; font-size: 18px; font-weight: 700; text-align: center; }
    }
  </style>
</head>
<body>
  <div id="captureGuardOverlay" class="capture-guard-overlay" role="alertdialog" aria-modal="true">
    <div class="capture-guard-card">
      <div class="capture-guard-badge">캡처 제한 안내</div>
      <div class="capture-guard-title">화면 캡처 및 외부 유출이 제한됩니다</div>
      <p class="capture-guard-desc">보안을 위해 화면 이탈·캡처 시도가 감지되면 화면이 보호됩니다.<br />확인 버튼을 눌러 신분증 화면으로 돌아가세요.</p>
      <button type="button" class="capture-guard-btn" onclick="dismissCaptureGuard()">화면으로 돌아가기</button>
    </div>
  </div>

  <section id="idScreen" class="screen active" aria-label="모바일 신분증">
    <div class="mobile-shell">
      <div class="gov-badge-row">
        <svg class="gov-badge-emblem" viewBox="0 0 100 100" fill="none" aria-label="대한민국 정부 마크">
          <path d="M27.5 44.2C27.2 22.8 44.6 7.5 65.4 9.2C85.8 10.9 99.6 28.4 98.5 50.2C97.5 69.5 85.4 84.8 68.4 91.6C81.2 83.2 89.2 68.4 88.6 51.6C87.9 32.1 72.3 17.8 53.6 18.6C39.2 19.2 28.4 30.1 27.5 44.2Z" fill="#d4243e" />
          <path d="M91.5 28.2C84.2 11.4 67.2 2.2 48.2 3.4C22.4 5.1 3.8 26.8 5.2 52.8C6.6 78.2 27.6 96.4 52.8 94.8C73.4 93.5 87.6 76.8 84.8 57.6C82.7 43.4 69.2 36.8 57.8 44.6C51.6 48.8 48.8 56.8 41.2 59.8C32.4 63.2 22.8 57.2 21.8 47.4C20.4 33.4 31.4 17.4 48.6 13.6C66.4 9.7 83.2 16.4 91.5 28.2Z" fill="#082f57" />
        </svg>
        <span>대한민국 정부 공식 인증</span>
      </div>

      <header class="top-header">
        <h1 class="top-title">모바일 신분증</h1>
        <button type="button" class="hamburger-btn" onclick="openEditModal()" aria-label="정보수정 메뉴" title="정보수정">☰</button>
      </header>

      <div class="portrait-wrap">
        <label for="portraitFileInput" class="portrait-card" title="증명사진 변경">
          <img id="portraitImg" alt="증명사진" style="display:none;" />
          <svg id="portraitSvg" viewBox="0 0 220 284" aria-label="증명사진">
            <rect width="220" height="284" fill="#d7dfeb" />
            <path d="M87 156 H133 V198 H87 Z" fill="#e0b395" />
            <path d="M22 284 C28 214 64 188 110 188 C156 188 192 214 198 284 Z" fill="#182234" />
            <polygon points="88,188 132,188 110,254" fill="#ffffff" />
            <path d="M67 100 C67 64 86 45 110 45 C134 45 153 64 153 100 C153 137 134 165 110 165 C86 165 67 137 67 100 Z" fill="#e7be9f" />
            <path d="M63 97 C61 52 84 31 112 31 C139 31 157 52 155 97 C150 74 139 62 122 60 C104 58 80 69 63 97 Z" fill="#16181f" />
          </svg>
        </label>
        <input id="portraitFileInput" type="file" accept="image/*" />
      </div>

      <div class="profile-qr-row">
        <div>
          <div id="viewName" class="profile-name">홍길동</div>
          <div id="viewBirth" class="profile-birth">******-*******</div>
          <div id="viewAddress" class="profile-address">경기도 파주시 심학산로<br />423번길 13-8 401호</div>
        </div>
        <div id="qrBox" class="qr-box" aria-label="스캔 전용 QR코드">
          <canvas id="qrCanvas" width="248" height="248"></canvas>
        </div>
      </div>

      <div class="timer-track"><div id="timerFill" class="timer-fill"></div></div>

      <div class="timer-center-group">
        <div id="timerLabel" class="timer-label" onclick="resetCountdown()">
          <span style="color:#1a56bd;font-weight:700;">남은시간</span>
          <span class="timer-seconds-red" id="timerText"><span id="timerSeconds">30</span>초</span>
        </div>
        <div class="scan-guide-text">QR코드를 스캔하세요</div>
        <div id="liveKoreanClock" class="live-clock-text">2026년12월19일 22시 58분 00초</div>
      </div>

      <div id="detailRows" class="detail-rows hidden">
        <div class="detail-item"><span class="detail-label">주민번호:</span><span id="viewResidentNo" class="detail-value detail-value-rrn">[RRN Omitted]</span></div>
        <div class="detail-item"><span class="detail-label">상세주소:</span><span id="viewDetailAddress" class="detail-value">경기도 파주시 심학산로 423번길 13-8 401호</span></div>
        <div class="detail-item"><span class="detail-label">발급일자:</span><span id="viewIssueDate" class="detail-value">2025.03.30</span></div>
        <div class="detail-item"><span class="detail-label">발급기관:</span><span id="viewIssueAuthority" class="detail-value">경기 파주시장</span></div>
      </div>

      <button id="detailToggleBtn" type="button" class="detail-toggle-btn" onclick="toggleDetailRows()">상세정보 표시</button>

      <p class="legal-notice">주민등록증 이미지 위•변조 및 부정 사용 금지<br />(위반 시 3년 이하의 징역 또는 3천만원 이하의 벌금)</p>
    </div>
  </section>

  <div id="editModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="editModalTitle">
    <div class="modal-card">
      <div class="modal-head">
        <h2 id="editModalTitle" class="modal-title">정보수정</h2>
        <button type="button" class="modal-close" onclick="closeEditModal()" aria-label="닫기">&times;</button>
      </div>
      <form onsubmit="handleSaveProfile(event)">
        <div class="field-group"><label class="field-label" for="inputName">이름</label><input id="inputName" class="field-input" type="text" required /></div>
        <div class="field-group"><label class="field-label" for="inputBirth">표시 생년월일 (예: 2007.03.30)</label><input id="inputBirth" class="field-input" type="text" required /></div>
        <div class="field-group"><label class="field-label" for="inputAddress">주소 (줄바꿈은 / 사용 가능)</label><input id="inputAddress" class="field-input" type="text" required /></div>
        <div class="field-group"><label class="field-label" for="inputResidentNo">상세 주민번호 표기</label><input id="inputResidentNo" class="field-input" type="text" required /></div>
        <div class="field-group"><label class="field-label" for="inputDetailAddress">상세주소</label><input id="inputDetailAddress" class="field-input" type="text" required /></div>
        <div class="field-group"><label class="field-label" for="inputIssueDate">발급일자</label><input id="inputIssueDate" class="field-input" type="text" required /></div>
        <div class="field-group"><label class="field-label" for="inputIssueAuthority">발급기관</label><input id="inputIssueAuthority" class="field-input" type="text" required /></div>
        <div class="field-group">
          <span class="field-label">증명사진</span>
          <div class="photo-actions">
            <button type="button" class="photo-pick-btn" onclick="openPortraitFileDialog()">사진 선택</button>
            <button type="button" class="photo-reset-btn" onclick="resetPortraitPhoto()">기본 사진 복원</button>
          </div>
        </div>
        <div class="modal-footer-actions">
          <button type="button" class="btn-cancel" onclick="closeEditModal()">취소</button>
          <button type="submit" class="btn-save">저장</button>
        </div>
      </form>
    </div>
  </div>

  <section id="verifyScreen" class="screen" aria-label="QR 인증 결과">
    <div class="verify-card">
      <div id="verifyIconCircle" class="verify-icon-circle" aria-hidden="true">
        <svg id="verifyIconOk" width="36" height="36" viewBox="0 0 24 24" fill="none">
          <path d="M5.5 12.5L9.8 16.8L18.5 7.5" stroke="#1652d8" stroke-width="2.8" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
        <svg id="verifyIconExpired" width="36" height="36" viewBox="0 0 24 24" fill="none" style="display:none;">
          <path d="M7 7L17 17M17 7L7 17" stroke="#d62828" stroke-width="2.8" stroke-linecap="round" />
        </svg>
      </div>
      <h2 id="verifyHeading" class="verify-heading">인증완료</h2>
      <p id="verifySub" class="verify-sub">모바일 신분증 확인이 완료되었습니다.</p>
      <div class="verify-summary">
        <div class="verify-line"><span class="verify-line-label">이름</span><span id="verifyMaskedName" class="verify-line-val">0*0</span></div>
        <div class="verify-line"><span class="verify-line-label">생년월일</span><span id="verifyBirthValue" class="verify-line-val">2007.03.30</span></div>
        <div class="verify-line"><span class="verify-line-label">확인 상태</span><span id="verifyStatusValue" class="verify-line-val ok">인증완료</span></div>
        <div class="verify-line">
          <span class="verify-line-label">확인 시각</span>
          <span class="verify-line-val">
            <button type="button" id="verifyTimestampToggle" class="verify-time-btn" onclick="toggleVerifyTimestampMode()">
              <span id="verifyTimestampValue"></span>
              <span id="verifyTimestampModeLabel" class="verify-time-badge">현재</span>
            </button>
          </span>
        </div>
      </div>
      <button type="button" class="verify-back-btn" onclick="navigateToId()">모바일 신분증으로 돌아가기</button>
    </div>
  </section>

  <script>
    // 기존 QR 렌더러 및 PWA 아이콘 초기화는 유지
    const SquareQrRenderer = (function () {
      const EXP = new Array(256), LOG = new Array(256);
      let val = 1;
      for (let i = 0; i < 255; i++) { EXP[i] = val; LOG[val] = i; val <<= 1; if (val & 0x100) val ^= 0x11d; }
      EXP[255] = EXP[0];
      const gfMul = (a, b) => (a === 0 || b === 0) ? 0 : EXP[(LOG[a] + LOG[b]) % 255];
      function rsEcc(data, eccLen) {
        let gen = [1];
        for (let k = 0; k < eccLen; k++) {
          const next = new Array(gen.length + 1).fill(0);
          for (let i = 0; i < gen.length; i++) { next[i] ^= gen[i]; next[i + 1] ^= gfMul(gen[i], EXP[k]); }
          gen = next;
        }
        const buf = data.concat(new Array(eccLen).fill(0));
        for (let i = 0; i < data.length; i++) {
          const lead = buf[i];
          if (lead !== 0) for (let j = 0; j < gen.length; j++) buf[i + j] ^= gfMul(lead, gen[j]);
        }
        return buf.slice(data.length);
      }
      const SPECS = {
        3: { version: 3, size: 29, dataWords: 44, eccPerBlock: 14, blocks: [1, 44, 0, 0], align: [6, 22] },
        4: { version: 4, size: 33, dataWords: 64, eccPerBlock: 18, blocks: [2, 32, 0, 0], align: [6, 26] },
        5: { version: 5, size: 37, dataWords: 84, eccPerBlock: 16, blocks: [1, 42, 1, 42], align: [6, 30] },
        6: { version: 6, size: 41, dataWords: 106, eccPerBlock: 24, blocks: [4, 26, 0, 0], align: [6, 34] },
        7: { version: 7, size: 45, dataWords: 122, eccPerBlock: 18, blocks: [1, 30, 4, 30], align: [6, 22, 38] },
        8: { version: 8, size: 49, dataWords: 152, eccPerBlock: 22, blocks: [2, 38, 2, 38], align: [6, 24, 42] }
      };
      function selectSpec(byteLen) {
        for (const v of [3, 4, 5, 6, 7, 8]) {
          const s = SPECS[v];
          if (byteLen <= Math.floor((s.dataWords * 8 - 12) / 8)) return s;
        }
        return SPECS[8];
      }
      function buildMatrix(payload) {
        const bytes = new TextEncoder().encode(payload);
        const spec = selectSpec(bytes.length);
        const maxBits = spec.dataWords * 8;
        const bits = [];
        const push = (v, n) => { for (let i = n - 1; i >= 0; i--) bits.push((v >> i) & 1); };
        push(0b0100, 4); push(Math.min(bytes.length, Math.floor((maxBits - 12) / 8)), 8);
        for (let i = 0; i < Math.min(bytes.length, Math.floor((maxBits - 12) / 8)); i++) push(bytes[i], 8);
        if (maxBits - bits.length > 0) push(0, Math.min(4, maxBits - bits.length));
        while (bits.length % 8 !== 0) bits.push(0);
        let p = 0;
        while (bits.length < maxBits) { push([0xec, 0x11][p++ % 2], 8); }
        const cws = [];
        for (let i = 0; i < maxBits; i += 8) { let c = 0; for (let b = 0; b < 8; b++) c = (c << 1) | bits[i + b]; cws.push(c); }
        const [b1c, b1w, b2c, b2w] = spec.blocks;
        const dBlks = [], eBlks = [];
        let off = 0;
        for (let i = 0; i < b1c; i++) { const blk = cws.slice(off, off + b1w); off += b1w; dBlks.push(blk); eBlks.push(rsEcc(blk, spec.eccPerBlock)); }
        for (let i = 0; i < b2c; i++) { const blk = cws.slice(off, off + b2w); off += b2w; dBlks.push(blk); eBlks.push(rsEcc(blk, spec.eccPerBlock)); }
        const inter = [];
        for (let i = 0; i < Math.max(b1w, b2w); i++) for (const b of dBlks) if (i < b.length) inter.push(b[i]);
        for (let i = 0; i < spec.eccPerBlock; i++) for (const b of eBlks) inter.push(b[i]);
        const stream = [];
        for (const cw of inter) for (let b = 7; b >= 0; b--) stream.push(((cw >> b) & 1) === 1);

        const size = spec.size;
        const grid = Array.from({ length: size }, () => new Array(size).fill(false));
        const func = Array.from({ length: size }, () => new Array(size).fill(false));
        const setF = (r, c, d) => { if (r >= 0 && r < size && c >= 0 && c < size) { grid[r][c] = d; func[r][c] = true; } };
        for (const [r0, c0] of [[0, 0], [0, size - 7], [size - 7, 0]]) {
          for (let r = -1; r <= 7; r++) for (let c = -1; c <= 7; c++) {
            const sep = r === -1 || r === 7 || c === -1 || c === 7;
            const out = r === 0 || r === 6 || c === 0 || c === 6;
            const inn = r >= 2 && r <= 4 && c >= 2 && c <= 4;
            setF(r0 + r, c0 + c, !sep && (out || inn));
          }
        }
        for (let i = 8; i < size - 8; i++) { setF(6, i, i % 2 === 0); setF(i, 6, i % 2 === 0); }
        setF(4 * spec.version + 9, 8, true);
        let bitPos = 0, up = true;
        for (let col = size - 1; col >= 1; col -= 2) {
          if (col === 6) col = 5;
          for (let step = 0; step < size; step++) {
            const row = up ? size - 1 - step : step;
            for (let o = 0; o < 2; o++) {
              const c = col - o;
              if (!func[row][c]) grid[row][c] = bitPos < stream.length ? stream[bitPos++] : false;
            }
          }
          up = !up;
        }
        return grid;
      }
      function draw(canvas, payload) {
        const ctx = canvas && canvas.getContext('2d');
        if (!ctx) return;
        const matrix = buildMatrix(payload);
        const quiet = 3, total = matrix.length + quiet * 2, cell = canvas.width / total;
        ctx.fillStyle = '#ffffff'; ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = '#000000';
        for (let r = 0; r < matrix.length; r++) for (let c = 0; c < matrix.length; c++) {
          if (matrix[r][c]) ctx.fillRect(Math.floor((c + quiet) * cell), Math.floor((r + quiet) * cell), Math.ceil(cell), Math.ceil(cell));
        }
      }
      return { draw };
    })();

    const STORAGE_KEY = 'mobile_id_profile_v2';
    const PORTRAIT_STORAGE_KEY = 'mobile_id_portrait_v1';
    const QR_SESSION_STORAGE_KEY = 'mobile_id_active_qr_v1';
    const INITIAL_SECONDS = 30;
    let remainingSec = INITIAL_SECONDS;
    let timerHandle = null;
    let useLiveVerifyTimestamp = true;
    let qrSequence = 0;
    let currentQrSession = null;
    let liveVerifyInterval = null;

    const userInfo = {
      name: '홍길동',
      birth: '2007.03.30',
      address: '경기도 파주시 심학산로\n423번길 13-8 401호',
      residentNo: '[RRN Omitted]',
      detailAddress: '경기도 파주시 심학산로 423번길 13-8 401호',
      issueDate: '2025.03.30',
      issueAuthority: '경기 파주시장'
    };

    function generateRandomNonce() {
      if (window.crypto && window.crypto.getRandomValues) {
        const arr = new Uint32Array(2);
        window.crypto.getRandomValues(arr);
        return (arr[0].toString(36) + arr[1].toString(36)).slice(0, 8);
      }
      return Math.random().toString(36).slice(2, 10);
    }

    function issueFreshQrSession() {
      qrSequence += 1;
      const now = Date.now();
      currentQrSession = {
        token: `${qrSequence.toString(36)}-${generateRandomNonce()}`,
        seq: qrSequence,
        issuedAt: now,
        expiresAt: now + INITIAL_SECONDS * 1000
      };
      try { sessionStorage.setItem(QR_SESSION_STORAGE_KEY, JSON.stringify(currentQrSession)); } catch (_) {}
      return currentQrSession;
    }

    function getVerifyUrl() {
      const base = window.location.href.split('#')[0];
      const session = currentQrSession || issueFreshQrSession();
      const params = new URLSearchParams({
        status: 'ok',
        qr: session.token,
        exp: String(session.expiresAt),
        name: userInfo.name || '',
        birth: userInfo.birth || ''
      });
      return `${base}#verify?${params.toString()}`;
    }

    function parseVerifyHashState() {
      const rawHash = window.location.hash || '';
      if (!rawHash.toLowerCase().startsWith('#verify')) return { active: false, status: 'none', payload: null };
      const params = new URLSearchParams(rawHash.includes('?') ? rawHash.split('?')[1] : '');
      const payload = { name: params.get('name') || '', birth: params.get('birth') || '' };
      const statusParam = params.get('status');
      if (statusParam === 'expired') return { active: true, status: 'expired', payload };
      if (statusParam === 'ok') {
        const expParam = Number(params.get('exp'));
        if (Number.isFinite(expParam) && expParam > 0 && Date.now() > expParam) {
          return { active: true, status: 'expired', payload };
        }
        return { active: true, status: 'ok', payload };
      }
      return { active: false, status: 'none', payload: null };
    }

    function maskName(name) {
      const n = String(name || '').trim();
      if (n.length <= 1) return n || '0*0';
      if (n.length === 2) return `${n[0]}*`;
      return `${n[0]}${'*'.repeat(n.length - 2)}${n[n.length - 1]}`;
    }

    function formatNowTimestamp(date) {
      const y = date.getFullYear();
      const m = String(date.getMonth() + 1).padStart(2, '0');
      const d = String(date.getDate()).padStart(2, '0');
      const hh = String(date.getHours()).padStart(2, '0');
      const mm = String(date.getMinutes()).padStart(2, '0');
      return `${y}.${m}.${d} ${hh}:${mm}`;
    }

    function updateVerifyTimestampDisplay() {
      const tsEl = document.getElementById('verifyTimestampValue');
      const badgeEl = document.getElementById('verifyTimestampModeLabel');
      if (!tsEl) return;
      tsEl.textContent = formatNowTimestamp(new Date());
      if (badgeEl) badgeEl.textContent = useLiveVerifyTimestamp ? '현재' : '고정';
    }

    function toggleVerifyTimestampMode() {
      useLiveVerifyTimestamp = !useLiveVerifyTimestamp;
      updateVerifyTimestampDisplay();
    }

    function renderVerifyScreenValues(isExpired, payload) {
      const nameEl = document.getElementById('verifyMaskedName');
      const birthEl = document.getElementById('verifyBirthValue');
      const statusEl = document.getElementById('verifyStatusValue');
      const headingEl = document.getElementById('verifyHeading');
      const subEl = document.getElementById('verifySub');
      const iconCircle = document.getElementById('verifyIconCircle');
      const iconOk = document.getElementById('verifyIconOk');
      const iconExpired = document.getElementById('verifyIconExpired');

      if (nameEl) nameEl.textContent = maskName((payload && payload.name) || userInfo.name);
      if (birthEl) birthEl.textContent = (payload && payload.birth) || userInfo.birth;

      if (isExpired) {
        headingEl.textContent = 'QR 유효시간 만료';
        headingEl.classList.add('expired');
        subEl.textContent = '제한 시간이 지나 이전 QR 코드는 만료되었습니다. 새 QR을 스캔하세요.';
        statusEl.textContent = '만료됨';
        statusEl.classList.remove('ok');
        statusEl.classList.add('expired');
        iconCircle.classList.add('expired');
        iconOk.style.display = 'none';
        iconExpired.style.display = 'block';
      } else {
        headingEl.textContent = '인증완료';
        headingEl.classList.remove('expired');
        subEl.textContent = '모바일 신분증 확인이 완료되었습니다.';
        statusEl.textContent = '인증완료';
        statusEl.classList.remove('expired');
        statusEl.classList.add('ok');
        iconCircle.classList.remove('expired');
        iconOk.style.display = 'block';
        iconExpired.style.display = 'none';
      }

      updateVerifyTimestampDisplay();
      if (liveVerifyInterval) clearInterval(liveVerifyInterval);
      liveVerifyInterval = setInterval(() => {
        if (useLiveVerifyTimestamp) updateVerifyTimestampDisplay();
      }, 1000);
    }

    function refreshQr(forceNewSession) {
      const canvas = document.getElementById('qrCanvas');
      if (!canvas) return;
      if (forceNewSession || !currentQrSession) issueFreshQrSession();
      SquareQrRenderer.draw(canvas, getVerifyUrl());
    }

    function render() {
      const idScreen = document.getElementById('idScreen');
      const verifyScreen = document.getElementById('verifyScreen');
      const state = parseVerifyHashState();
      if (state.active) {
        renderVerifyScreenValues(state.status === 'expired', state.payload);
        idScreen.classList.remove('active');
        verifyScreen.classList.add('active');
      } else {
        verifyScreen.classList.remove('active');
        idScreen.classList.add('active');
        refreshQr(false);
      }
    }

    function loadSavedUserInfo() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) Object.assign(userInfo, JSON.parse(saved));
        const p = localStorage.getItem(PORTRAIT_STORAGE_KEY);
        if (p) {
          const img = document.getElementById('portraitImg');
          const svg = document.getElementById('portraitSvg');
          img.src = p; img.style.display = 'block'; svg.style.display = 'none';
        }
      } catch (_) {}
    }

    function renderUserInfo() {
      document.getElementById('viewName').textContent = userInfo.name;
      document.getElementById('viewBirth').textContent = userInfo.birth;
      document.getElementById('viewAddress').innerHTML = String(userInfo.address).split(/\r?\n/).join('<br />');
      document.getElementById('viewResidentNo').textContent = userInfo.residentNo;
      document.getElementById('viewDetailAddress').textContent = userInfo.detailAddress;
      document.getElementById('viewIssueDate').textContent = userInfo.issueDate;
      document.getElementById('viewIssueAuthority').textContent = userInfo.issueAuthority;
    }

    function updateLiveKoreanClock() {
      const el = document.getElementById('liveKoreanClock');
      if (!el) return;
      const now = new Date();
      const pad = (n) => String(n).padStart(2, '0');
      el.textContent = `${now.getFullYear()}년${pad(now.getMonth() + 1)}월${pad(now.getDate())}일 ${pad(now.getHours())}시 ${pad(now.getMinutes())}분 ${pad(now.getSeconds())}초`;
    }

    function updateTimerUi() {
      document.getElementById('timerFill').style.width = `${Math.max(0, Math.min(100, (remainingSec / INITIAL_SECONDS) * 100))}%`;
      document.getElementById('timerSeconds').textContent = String(remainingSec);
    }

    function resetCountdown() {
      remainingSec = INITIAL_SECONDS;
      updateTimerUi();
      refreshQr(true);
    }

    function startCountdownLoop() {
      if (timerHandle) clearInterval(timerHandle);
      updateTimerUi();
      updateLiveKoreanClock();
      timerHandle = setInterval(() => {
        updateLiveKoreanClock();
        if (remainingSec > 0) {
          remainingSec -= 1;
          updateTimerUi();
        } else {
          resetCountdown();
        }
      }, 1000);
    }

    function toggleDetailRows() {
      const rows = document.getElementById('detailRows');
      const btn = document.getElementById('detailToggleBtn');
      const hidden = rows.classList.toggle('hidden');
      btn.textContent = hidden ? '상세정보 표시' : '상세정보 닫기';
    }

    function openEditModal() {
      document.getElementById('inputName').value = userInfo.name;
      document.getElementById('inputBirth').value = userInfo.birth;
      document.getElementById('inputAddress').value = userInfo.address.replace(/\n/g, ' / ');
      document.getElementById('inputResidentNo').value = userInfo.residentNo;
      document.getElementById('inputDetailAddress').value = userInfo.detailAddress;
      document.getElementById('inputIssueDate').value = userInfo.issueDate;
      document.getElementById('inputIssueAuthority').value = userInfo.issueAuthority;
      document.getElementById('editModal').classList.add('open');
    }

    function closeEditModal() { document.getElementById('editModal').classList.remove('open'); }

    function handleSaveProfile(e) {
      e.preventDefault();
      const rawAddr = document.getElementById('inputAddress').value.trim();
      userInfo.name = document.getElementById('inputName').value.trim() || userInfo.name;
      userInfo.birth = document.getElementById('inputBirth').value.trim() || userInfo.birth;
      userInfo.address = rawAddr.includes('/') ? rawAddr.split('/').map(s => s.trim()).filter(Boolean).join('\n') : rawAddr;
      userInfo.residentNo = document.getElementById('inputResidentNo').value.trim() || userInfo.residentNo;
      userInfo.detailAddress = document.getElementById('inputDetailAddress').value.trim() || userInfo.detailAddress;
      userInfo.issueDate = document.getElementById('inputIssueDate').value.trim() || userInfo.issueDate;
      userInfo.issueAuthority = document.getElementById('inputIssueAuthority').value.trim() || userInfo.issueAuthority;
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify(userInfo)); } catch (_) {}
      renderUserInfo();
      refreshQr(true);
      closeEditModal();
    }

    function openPortraitFileDialog() { document.getElementById('portraitFileInput').click(); }
    function resetPortraitPhoto() {
      try { localStorage.removeItem(PORTRAIT_STORAGE_KEY); } catch (_) {}
      document.getElementById('portraitImg').style.display = 'none';
      document.getElementById('portraitSvg').style.display = 'block';
    }
    function bindPortraitUpload() {
      document.getElementById('portraitFileInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = document.getElementById('portraitImg');
          img.src = ev.target.result; img.style.display = 'block';
          document.getElementById('portraitSvg').style.display = 'none';
          try { localStorage.setItem(PORTRAIT_STORAGE_KEY, ev.target.result); } catch (_) {}
        };
        reader.readAsDataURL(file);
      });
    }

    function navigateToId() {
      window.history.replaceState(null, '', window.location.href.split('#')[0]);
      render();
    }

    function triggerCaptureGuard() {
      document.body.classList.add('capture-shielded');
      document.getElementById('captureGuardOverlay').classList.add('active');
    }
    function dismissCaptureGuard() {
      document.getElementById('captureGuardOverlay').classList.remove('active');
      document.body.classList.remove('capture-shielded');
    }

    window.addEventListener('hashchange', render);
    window.addEventListener('DOMContentLoaded', () => {
      loadSavedUserInfo();
      renderUserInfo();
      refreshQr(true);
      bindPortraitUpload();
      startCountdownLoop();
      render();
    });
  </script>
</body>
</html>
