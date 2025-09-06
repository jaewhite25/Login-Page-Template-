# Login-Page-Template-
Here's how a lot of Login pages for companies are coded 
Here's the HTML: 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Fancy Login Page</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="login-container">
    <h2>Welcome Back</h2>
    <form id="loginForm">
      <div class="form-group">
        <input type="text" id="username" required placeholder=" " />
        <label for="username">Username</label>
      </div>
      <div class="form-group">
        <input type="password" id="password" required placeholder=" " />
        <label for="password">Password</label>
      </div>

      <div class="extras">
        <label>
          <input type="checkbox" id="rememberMe" />
          Remember Me
        </label>
        <a href="#" class="forgot">Forgot Password?</a>
      </div>

      <button type="submit" class="btn">Login</button>
      <div class="error-message" id="errorMessage"></div>

      <div class="social-login">
        <p>Or login with</p>
        <div class="social-buttons">
          <button type="button" class="social google">Google</button>
          <button type="button" class="social facebook">Facebook</button>
        </div>
      </div>

      <p class="signup-text">Don’t have an account? <a href="#">Sign up</a></p>
    </form>
  </div>

  <script src="script.js"></script>
</body>
</html>
Here's the CSS: 
.signup-text {
  margin-top: 1.5rem;
  text-align: center;
  font-size: 0.95rem;
  color: #555;
}

.signup-text a {
  color: #6a82fb;
  text-decoration: none;
  font-weight: bold;
}
.signup-text a:hover {
  text-decoration: underline;
}
// Here's the Javascript // 
const loginForm = document.getElementById('loginForm');
const errorMessage = document.getElementById('errorMessage');

loginForm.addEventListener('submit', async function(e) {
  e.preventDefault();

  const username = document.getElementById('username').value.trim();
  const password = document.getElementById('password').value.trim();

  errorMessage.style.display = "none"; // reset error

  try {
    // Example API endpoint (ReqRes demo API)
    const response = await fetch("https://reqres.in/api/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        email: username,     // API expects "email"
        password: password
      })
    });

    if (!response.ok) {
      throw new Error("Login failed");
    }

    const data = await response.json();

    // ✅ If login successful
    alert("Login successful! Token: " + data.token);

    // Save token in localStorage if "Remember Me" is checked
    if (document.getElementById('rememberMe').checked) {
      localStorage.setItem("authToken", data.token);
    }

    // Redirect user after login (example: dashboard.html)
    window.location.href = "dashboard.html";

  } catch (error) {
    errorMessage.textContent = "Invalid username or password";
    errorMessage.style.display = "block";
  }
});
