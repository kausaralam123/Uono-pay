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
    <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#fff8f0">
<title>ShaktiPay - Register</title>
<style>
:root{--orange:#f58200;--orange2:#ff9d00;--ink:#402817;--muted:#a58d79;--paper:#fff8f0}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;font-family:Arial,Helvetica,sans-serif;background:linear-gradient(to bottom,#fff8f0 0%,#fff8f0 51%,#f1f7ff 51%,#f1f7ff 100%);color:var(--ink)}
.topbar{height:136px;display:flex;align-items:center;justify-content:center;position:relative;padding-top:25px}
.back{position:absolute;left:22px;top:78px;border:0;background:none;padding:0;cursor:pointer;color:#302b27}
.back svg{width:42px;height:42px}
h1{font-size:36px;font-weight:600;margin:0}
main{width:min(100% - 40px,490px);margin:24px auto 0}
.field{height:84px;border-radius:25px;background:#fff;border:1px solid #f0e6dc;box-shadow:0 6px 18px #d9a36d12;display:flex;align-items:center;gap:20px;padding:0 30px;margin-bottom:23px}
.field svg{width:46px;height:46px;flex:none;stroke:#303030;stroke-width:1.7;fill:none;stroke-linecap:round;stroke-linejoin:round}
.field input{min-width:0;width:100%;border:0;outline:0;background:transparent;font-size:27px;color:#333}
.field input::placeholder{color:var(--muted);opacity:1}
.phone-code{font-size:24px;font-weight:700;color:#e87500;white-space:nowrap;border-right:1px solid #ead8c7;padding-right:17px}
.otp{gap:18px;padding-right:20px}
.otp button{border:0;border-radius:13px;background:#ffb77f;color:white;font-size:24px;font-weight:600;padding:13px 24px;cursor:pointer;white-space:nowrap}
.signup{height:86px;width:100%;border:0;border-radius:48px;background:linear-gradient(100deg,#ff8500,#f69a00);color:white;font-size:30px;font-weight:600;box-shadow:0 10px 22px #ed84002b;cursor:pointer;margin-top:12px}
.status{display:none;margin:14px 5px 0;padding:12px 15px;background:#fff0dc;color:#884000;border-radius:12px;font-size:15px}
.status.show{display:block}
@media(max-width:430px){.topbar{height:136px}h1{font-size:34px}.field{height:82px;padding:0 25px;gap:17px;margin-bottom:23px}.field input{font-size:25px}.field svg{width:44px;height:44px}.phone-code{font-size:22px;padding-right:14px}.otp button{font-size:21px;padding:13px 20px}.signup{height:86px;font-size:28px}}
@media(max-width:360px){main{width:calc(100% - 28px)}.field{padding:0 17px;gap:12px}.field input{font-size:22px}.otp button{padding:12px 14px}.phone-code{font-size:19px}}
</style>
</head>
<body>
<header class="topbar">
<button class="back" id="backBtn" aria-label="Go back">
<svg viewBox="0 0 48 48" fill="none" stroke="currentColor" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M25 9 10 24l15 15M11 24h29"/></svg>
</button>
<h1>Register</h1>
</header>
<main>
<form id="registerForm">
<label class="field">
<svg viewBox="0 0 48 48"><circle cx="24" cy="24" r="21"/><circle cx="24" cy="18" r="7"/><path d="M10 40c2-8 7-12 14-12s12 4 14 12"/></svg>
<input id="username" placeholder="User Name" autocomplete="name" required>
</label>
<label class="field">
<svg viewBox="0 0 48 48"><rect x="7" y="21" width="34" height="25" rx="2"/><path d="M13 21V14a11 11 0 0 1 22 0v7M24 29v9"/></svg>
<input id="password" type="password" placeholder="Password" autocomplete="new-password" minlength="6" required>
</label>
<label class="field">
<svg viewBox="0 0 48 48"><path d="M14 5c-3-1-6 2-7 5-2 7 5 18 12 25s18 14 25 12c3-1 6-4 5-7l-3-8-10-4-6 6c-5-2-10-7-12-12l6-6-4-10z" transform="translate(-2 -1) scale(.88)"/></svg>
<span class="phone-code">+91</span>
<input id="phone" type="tel" inputmode="numeric" placeholder="Phone" autocomplete="tel-national" pattern="[0-9]{10}" maxlength="10" required>
</label>
<label class="field otp">
<svg viewBox="0 0 48 48"><rect x="4" y="8" width="40" height="31" rx="2"/><path d="m5 10 19 16L43 10"/></svg>
<input id="otp" inputmode="numeric" maxlength="6" placeholder="OTP Code">
<button type="button" id="sendOtp">Send</button>
</label>
<label class="field">
<svg viewBox="0 0 48 48"><path d="M18 29 12 23a9 9 0 0 1 13-13l6 6M30 19l6 6a9 9 0 0 1-13 13l-6-6M17 31l14-14"/></svg>
<input id="invite" placeholder="Invite Code">
</label>
<button class="signup" type="submit">Sign Up</button>
<p class="status" id="status" role="status"></p>
</form>
</main>
<script>
const statusBox=document.getElementById('status');
function showStatus(text){statusBox.textContent=text;statusBox.classList.add('show')}
document.getElementById('backBtn').addEventListener('click',()=>{if(history.length>1)history.back();else showStatus('Login page का लिंक यहाँ जोड़ें।')});
document.getElementById('sendOtp').addEventListener('click',()=>{
 const phone=document.getElementById('phone').value.trim();
 if(!/^[0-9]{10}$/.test(phone)){showStatus('कृपया पहले 10 अंकों का सही मोबाइल नंबर दर्ज करें।');return}
 showStatus('यह UI डेमो है। असली OTP भेजने के लिए SMS/OTP API जोड़नी होगी।');
});
document.getElementById('registerForm').addEventListener('submit',e=>{
 e.preventDefault();
 const username=document.getElementById('username').value.trim();
 const phone=document.getElementById('phone').value.trim();
 const password=document.getElementById('password').value;
 if(!username){showStatus('कृपया User Name दर्ज करें।');return}
 if(!/^[0-9]{10}$/.test(phone)){showStatus('कृपया 10 अंकों का सही मोबाइल नंबर दर्ज करें।');return}
 if(password.length<6){showStatus('Password कम से कम 6 अक्षर का होना चाहिए।');return}
 if(!/^[0-9]{4,6}$/.test(document.getElementById('otp').value.trim())){showStatus('कृपया OTP Code दर्ज करें।');return}
 showStatus('Registration UI तैयार है। अकाउंट बनाने के लिए backend, OTP verification और database जोड़ना होगा।');
});
</script>
</body>
</html>
  </script>
</body>
</html>
