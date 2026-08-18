# 24BDA70363-1.3.1-sandesh-sharma-FULL-STACK
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JWT Authentication Experiment</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:linear-gradient(135deg,#eef2ff,#f8fafc);color:#172033;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:20px}
.card{width:min(100%,520px);background:#fff;border-radius:20px;padding:30px;box-shadow:0 15px 45px #00000018}
h1{margin:8px 0}.sub{color:#667085}.badge{display:inline-block;background:#eef2ff;color:#4338ca;padding:7px 11px;border-radius:20px;font-size:12px;font-weight:bold}
.tabs{display:flex;gap:8px;margin:25px 0 18px}.tab{flex:1;padding:12px;border:0;border-radius:9px;cursor:pointer}.active{background:#4f46e5;color:white}
form{display:grid;gap:9px}label{font-weight:bold;margin-top:7px}input{padding:13px;border:1px solid #d0d5dd;border-radius:9px;font-size:15px}
button.primary,button.secondary{width:100%;padding:13px;border:0;border-radius:9px;margin-top:12px;cursor:pointer;font-size:15px}
.primary{background:#4f46e5;color:#fff}.secondary{background:#eef0f4}
.message{min-height:24px;margin-top:15px;font-weight:bold}.success{color:#087443}.error{color:#c1121f}
.hidden{display:none}.profile{background:#f8fafc;border:1px solid #e4e7ec;border-radius:12px;padding:18px;margin:20px 0}
pre{background:#101828;color:#d1fadf;padding:15px;border-radius:10px;white-space:pre-wrap;overflow:auto}
.info{border-top:1px solid #eaecf0;margin-top:24px;padding-top:15px}.info li{margin:8px 0}
</style>
</head>
<body>

<div class="card">
  <span class="badge">COLLEGE EXPERIMENT</span>
  <h1>JWT Authentication</h1>
  <p class="sub">JSON Web Token based secure authentication demo</p>

  <div id="auth">
    <div class="tabs">
      <button class="tab active" id="loginTab" onclick="setMode('login')">Login</button>
      <button class="tab" id="registerTab" onclick="setMode('register')">Register</button>
    </div>

    <form onsubmit="submitAuth(event)">
      <div id="nameBox" class="hidden">
        <label>Name</label>
        <input id="name" placeholder="Enter your name">
      </div>

      <label>Email</label>
      <input id="email" type="email" placeholder="student@example.com" required>

      <label>Password</label>
      <input id="password" type="password" placeholder="Minimum 6 characters" minlength="6" required>

      <button class="primary" id="submitBtn">Login</button>
    </form>
  </div>

  <div id="dashboard" class="hidden">
    <h2>🔐 Protected Dashboard</h2>
    <p>You have successfully authenticated using JWT.</p>

    <div class="profile">
      <h3>User Profile</h3>
      <p><b>Name:</b> <span id="userName"></span></p>
      <p><b>Email:</b> <span id="userEmail"></span></p>
      <p><b>User ID:</b> <span id="userId"></span></p>
    </div>

    <button class="primary" onclick="accessProtected()">Access Protected Resource</button>
    <pre id="apiResult">Click the button to verify the JWT and access the protected resource.</pre>
    <button class="secondary" onclick="logout()">Logout</button>
  </div>

  <div id="message" class="message"></div>

  <div class="info">
    <h3>Experiment Concepts</h3>
    <ul>
      <li>Stateless authentication</li>
      <li>JWT token generation and verification</li>
      <li>Token-based session management</li>
      <li>Protected resources</li>
      <li>Secure password handling concept</li>
    </ul>
  </div>
</div>

<script>
let mode = "login";
let currentToken = localStorage.getItem("demo_jwt");
let currentUser = JSON.parse(localStorage.getItem("demo_user") || "null");

function setMode(newMode){
  mode = newMode;
  document.getElementById("loginTab").classList.toggle("active", mode==="login");
  document.getElementById("registerTab").classList.toggle("active", mode==="register");
  document.getElementById("nameBox").classList.toggle("hidden", mode!=="register");
  document.getElementById("submitBtn").textContent = mode==="register" ? "Create Account" : "Login";
  showMessage("");
}

function showMessage(text,type=""){
  const el=document.getElementById("message");
  el.textContent=text;
  el.className="message "+type;
}

function base64url(obj){
  return btoa(JSON.stringify(obj)).replace(/\+/g,"-").replace(/\//g,"_").replace(/=+$/,"");
}

/* Educational JWT creation.
   In a real application the JWT must be signed and verified by a backend. */
function createDemoJWT(user){
  const header={alg:"HS256",typ:"JWT"};
  const payload={
    sub:user.id,
    email:user.email,
    name:user.name,
    iat:Math.floor(Date.now()/1000),
    exp:Math.floor(Date.now()/1000)+3600
  };
  return base64url(header)+"."+base64url(payload)+".DEMO_SIGNATURE";
}

function readJWT(token){
  try{
    const payload=JSON.parse(atob(token.split(".")[1].replace(/-/g,"+").replace(/_/g,"/")));
    return payload;
  }catch(e){return null}
}

function submitAuth(e){
  e.preventDefault();

  const email=document.getElementById("email").value.trim().toLowerCase();
  const password=document.getElementById("password").value;

  if(password.length<6){
    showMessage("Password must contain at least 6 characters.","error");
    return;
  }

  let users=JSON.parse(localStorage.getItem("demo_users") || "[]");

  if(mode==="register"){
    const name=document.getElementById("name").value.trim();
    if(name.length<2){
      showMessage("Please enter your name.","error");
      return;
    }

    if(users.some(u=>u.email===email)){
      showMessage("User already exists. Please login.","error");
      return;
    }

    const user={
      id:"USR-"+Date.now(),
      name,
      email,
      password
    };

    users.push(user);
    localStorage.setItem("demo_users",JSON.stringify(users));
    loginUser(user);
    showMessage("Registration successful! JWT generated.","success");
  }else{
    const user=users.find(u=>u.email===email && u.password===password);

    if(!user){
      showMessage("Invalid email or password.","error");
      return;
    }

    loginUser(user);
    showMessage("Login successful! JWT generated.","success");
  }
}

function loginUser(user){
  currentUser=user;
  currentToken=createDemoJWT(user);

  localStorage.setItem("demo_user",JSON.stringify(user));
  localStorage.setItem("demo_jwt",currentToken);

  document.getElementById("auth").classList.add("hidden");
  document.getElementById("dashboard").classList.remove("hidden");

  document.getElementById("userName").textContent=user.name;
  document.getElementById("userEmail").textContent=user.email;
  document.getElementById("userId").textContent=user.id;
}

function accessProtected(){
  const payload=readJWT(currentToken);
  const now=Math.floor(Date.now()/1000);

  if(!payload){
    showMessage("Invalid JWT.","error");
    return;
  }

  if(payload.exp < now){
    showMessage("JWT has expired. Please login again.","error");
    logout();
    return;
  }

  document.getElementById("apiResult").textContent=JSON.stringify({
    success:true,
    message:"Access granted to protected resource.",
    authentication:"JWT verified",
    tokenType:"Bearer",
    user:{
      id:payload.sub,
      name:payload.name,
      email:payload.email
    },
    tokenExpires:new Date(payload.exp*1000).toLocaleString()
  },null,2);

  showMessage("Protected resource accessed successfully.","success");
}

function logout(){
  currentToken=null;
  currentUser=null;
  localStorage.removeItem("demo_jwt");
  localStorage.removeItem("demo_user");

  document.getElementById("dashboard").classList.add("hidden");
  document.getElementById("auth").classList.remove("hidden");
  document.getElementById("apiResult").textContent="Click the button to verify the JWT and access the protected resource.";
  showMessage("Logged out successfully.","success");
  setMode("login");
}

if(currentToken && currentUser){
  loginUser(currentUser);
}
</script>
</body>
</html>
