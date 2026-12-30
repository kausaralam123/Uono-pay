# Uono-pay
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#fff8f0" />
  <title>uonoPay | Sign In</title>
  <style>
    :root {
      --navy: #092f4d;
      --orange: #f28a00;
      --orange-dark: #d96a00;
      --muted: #a58d79;
      --paper: #fff8f0;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      color: var(--navy);
      background: radial-gradient(ellipse at 50% 45%, #fffdf9 0%, var(--paper) 72%);
      font-family: Arial, Helvetica, sans-serif;
    }
    .page {
      min-height: 100vh;
      width: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 8vh 22px 28px;
    }
    .brand {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin: 2vh 0 10vh;
    }
    .logo {
      width: 142px;
      height: 142px;
      border: 7px solid var(--navy);
      border-right-color: var(--orange);
      border-bottom-color: var(--orange);
      border-radius: 50%;
      display: grid;
      place-items: center;
      position: relative;
      transform: rotate(-12deg);
      box-shadow: inset 0 0 0 5px #fff8f0, inset 0 0 0 8px var(--orange);
    }
    .logo span {
      transform: rotate(12deg);
      font-size: 83px;
      line-height: 1;
      font-weight: 800;
      font-family: Georgia, serif;
      letter-spacing: -15px;
      margin-left: -12px;
      background: linear-gradient(135deg, var(--navy) 42%, #f6a000 43%, #d96a00 80%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .brand-name {
      margin-top: 13px;
      font-size: clamp(34px, 8vw, 48px);
      line-height: 1;
      font-weight: 800;
      letter-spacing: -1.8px;
    }
    .brand-name span { color: var(--orange); }
    .login-card { width: min(100%, 460px); }
    .field {
      height: 64px;
      display: flex;
      align-items: center;
      gap: 18px;
      padding: 0 25px;
      margin-bottom: 17px;
      background: #fff;
      border: 1px solid #f1e7dc;
      border-radius: 40px;
      box-shadow: 0 7px 20px rgba(211, 143, 76, .07);
    }
    .field svg { width: 31px; height: 31px; flex: 0 0 auto; stroke: #262626; }
    .field input {
      width: 100%;
      border: 0;
      outline: 0;
      background: transparent;
      color: #333;
      font-size: 23px;
      min-width: 0;
    }
    .field input::placeholder { color: var(--muted); opacity: 1; }
    .options {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 8px 7px 0;
      color: var(--orange-dark);
      font-size: 17px;
    }
    a { color: var(--orange-dark); text-decoration: underline; cursor: pointer; }
    .remember { display: inline-flex; align-items: center; gap: 9px; white-space: nowrap; }
    .remember input { width: 19px; height: 19px; accent-color: var(--orange); }
    .agreement {
      margin: 52px 0 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      color: #917d6c;
      font-size: 16px;
      flex-wrap: wrap;
    }
    .tick {
      display: inline-grid;
      place-items: center;
      width: 21px;
      height: 21px;
      color: white;
      background: #58c76a;
      border-radius: 50%;
      font-size: 14px;
      font-weight: bold;
    }
    .agreement input { accent-color: #58c76a; }
    .submit {
      width: 100%;
      height: 68px;
      border: 0;
      border-radius: 40px;
      color: #fff;
      background: linear-gradient(100deg, #ff8500, #f69a00);
      font-size: 27px;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 10px 22px rgba(237, 132, 0, .18);
      transition: transform .15s ease, filter .15s ease;
    }
    .submit:hover { filter: brightness(1.04); transform: translateY(-1px); }
    .forgot { display: block; text-align: center; margin-top: 75px; font-size: 17px; }
    .version {
      margin-top: auto;
      padding-top: 50px;
      align-self: flex-end;
      color: #9e9389;
      font-size: 15px;
      letter-spacing: 1px;
    }
    .message {
      display: none;
      margin: 14px 6px 0;
      padding: 11px 14px;
      border-radius: 12px;
      color: #8a3e00;
      background: #fff0dc;
      font-size: 14px;
    }
    .message.show { display: block; }
    dialog {
      width: min(90vw, 420px);
      border: 0;
      border-radius: 18px;
      padding: 24px;
      color: #253746;
      box-shadow: 0 20px 70px #0003;
    }
    dialog::backdrop { background: #17212b88; }
    dialog h2 { margin-top: 0; }
    dialog button {
      border: 0;
      border-radius: 20px;
      background: var(--orange);
      color: white;
      padding: 10px 24px;
      cursor: pointer;
    }
    @media (max-width: 420px) {
      .page { padding-top: 7vh; }
      .brand { margin-bottom: 8vh; }
      .logo { width: 125px; height: 125px; }
      .logo span { font-size: 73px; }
      .field { height: 58px; padding: 0 20px; }
      .field input { font-size: 20px; }
      .options { font-size: 15px; }
      .agreement { margin-top: 42px; font-size: 14px; }
      .submit { height: 62px; font-size: 24px; }
      .forgot { margin-top: 60px; }
    }
  </style>
</head>
<body>
  <main class="page">
    <header class="brand" aria-label="uonoPay">
      <div class="logo" aria-hidden="true"><span>Ｓ</span></div>
      <div class="brand-name">uono<span>Pay</span></div>
    </header>

    <section class="login-card" aria-label="Sign in form">
      <form id="loginForm">
        <label class="field">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="12" cy="12" r="10"></circle><circle cx="12" cy="9" r="3.2"></circle><path d="M5.5 20c.8-3.4 3.1-5.1 6.5-5.1s5.7 1.7 6.5 5.1"></path>
          </svg>
          <input id="phone" name="phone" type="tel" inputmode="numeric" autocomplete="tel" placeholder="Phone" aria-label="Phone number" required />
        </label>
        <label class="field">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <rect x="4" y="10" width="16" height="12" rx="1.5"></rect><path d="M7 10V6a5 5 0 0 1 10 0v4M12 14v4"></path>
          </svg>
          <input id="password" name="password" type="password" autocomplete="current-password" placeholder="Password" aria-label="Password" required />
        </label>

        <div class="options">
          <a href="#" id="registerLink">Register</a>
          <label class="remember"><input type="checkbox" id="remember" /> Remember Me</label>
        </div>

        <label class="agreement">
          <input type="checkbox" id="agree" checked required hidden />
          <span class="tick" aria-hidden="true">✓</span>
          <span>Agree <a href="#" id="privacyLink">"User Privacy Agreement"</a></span>
        </label>

        <button class="submit" type="submit">Sign In</button>
        <p class="message" id="message" role="status"></p>
      </form>
      <a class="forgot" href="#" id="forgotLink">Forget Password</a>
    </section>

    <div class="version">v1.5.6</div>
  </main>

  <dialog id="infoDialog">
    <h2 id="dialogTitle">uonoPay</h2>
    <p id="dialogText"></p>
    <button id="closeDialog" type="button">Close</button>
  </dialog>

  <script>
    const form = document.getElementById('loginForm');
    const message = document.getElementById('message');
    const dialog = document.getElementById('infoDialog');

    function showDialog(title, text) {
      document.getElementById('dialogTitle').textContent = title;
      document.getElementById('dialogText').textContent = text;
      dialog.showModal();
    }

    document.getElementById('closeDialog').addEventListener('click', () => dialog.close());

    form.addEventListener('submit', (event) => {
      event.preventDefault();
      const phone = document.getElementById('phone').value.trim();
      const password = document.getElementById('password').value;
      if (!/^[0-9+\-\s]{8,15}$/.test(phone)) {
        message.textContent = 'कृपया सही फोन नंबर दर्ज करें।';
        message.classList.add('show');
        return;
      }
      if (password.length < 6) {
        message.textContent = 'पासवर्ड कम से कम 6 अक्षर का होना चाहिए।';
        message.classList.add('show');
        return;
      }
      if (!document.getElementById('agree').checked) {
        message.textContent = 'आगे बढ़ने के लिए Privacy Agreement स्वीकार करें।';
        message.classList.add('show');
        return;
      }
      message.textContent = 'डेमो लॉगिन फॉर्म तैयार है। असली Sign In के लिए backend/API जोड़ना होगा।';
      message.classList.add('show');
    });

    document.getElementById('registerLink').addEventListener('click', (e) => {
      e.preventDefault();
      showDialog('Register', 'यहाँ registration page या signup API जोड़ी जा सकती है।');
    });
    document.getElementById('forgotLink').addEventListener('click', (e) => {
      e.preventDefault();
      showDialog('Forget Password', 'यहाँ OTP या password reset प्रक्रिया जोड़ी जा सकती है।');
    });
    document.getElementById('privacyLink').addEventListener('click', (e) => {
      e.preventDefault();
      showDialog('User Privacy Agreement', 'अपनी वेबसाइट की वास्तविक privacy policy का टेक्स्ट यहाँ जोड़ें।');
    });
  </script>
</body>
</html>
