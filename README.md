# Takshh
Simple login page 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login Page</title>
    <style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #0b0b12;
    color: white;
    min-height: 100vh;
}

/* Needed so the hidden page really stays hidden */
[hidden] {
    display: none !important;
}

.container {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 20px;
}

.login-box {
    width: 100%;
    max-width: 400px;
    padding: 40px 35px;
    background: #15151f;
    border: 1px solid #29293a;
    border-radius: 15px;
    box-shadow: 0 0 30px rgba(100, 70, 255, 0.12);
}

h1 {
    text-align: center;
    font-size: 30px;
    margin-bottom: 10px;
}

.subtitle {
    text-align: center;
    color: #9292a3;
    font-size: 14px;
    margin-bottom: 30px;
}

.input-group {
    margin-bottom: 20px;
}

.input-group label {
    display: block;
    font-size: 14px;
    margin-bottom: 8px;
    color: #d0d0dc;
}

.input-group input {
    width: 100%;
    padding: 13px;
    background: #20202c;
    border: 1px solid #353545;
    border-radius: 8px;
    color: white;
    outline: none;
}

.input-group input:focus {
    border-color: #8065ff;
}

.options {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 12px;
    margin-bottom: 25px;
    gap: 8px;
}

.remember {
    display: flex;
    align-items: center;
    gap: 5px;
    color: #aaaabb;
}

a {
    color: #927cff;
    text-decoration: none;
}

button {
    width: 100%;
    padding: 13px;
    background: #7455f7;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #5d3de0;
}

.signup {
    text-align: center;
    margin-top: 25px;
    font-size: 13px;
    color: #aaaabb;
}
    </style>
</head>
<body>

    <!-- ================= LOGIN PAGE ================= -->
    <div class="container" id="loginPage">
        <div class="login-box">

            <h1>Welcome Back</h1>
            <p class="subtitle">Login to continue your journey</p>

            <form>
                <div class="input-group">
                    <label>Email Address</label>
                    <input type="email" placeholder="Enter your email" required>
                </div>

                <div class="input-group">
                    <label>Password</label>
                    <input type="password" placeholder="Enter your password" required>
                </div>

                <div class="options">
                    <label class="remember">
                        <input type="checkbox">
                        Remember me
                    </label>

                    <a href="#">Forgot Password?</a>
                </div>

                <button type="submit">Login</button>
            </form>

            <p class="signup">
                Don't have an account?
                <a href="#signup" onclick="showPage('signup'); return false;">Sign Up</a>
            </p>

        </div>
    </div>

    <!-- ================= SIGN UP PAGE ================= -->
    <div class="container" id="signupPage" hidden>
        <div class="login-box">

            <h1>Create Account</h1>
            <p class="subtitle">Join us and get started today</p>

            <form>
                <div class="input-group">
                    <label>Full Name</label>
                    <input type="text" placeholder="Enter your name" required>
                </div>

                <div class="input-group">
                    <label>Email Address</label>
                    <input type="email" placeholder="Enter your email" required>
                </div>

                <div class="input-group">
                    <label>Password</label>
                    <input type="password" placeholder="Create password" required>
                </div>

                <div class="input-group">
                    <label>Confirm Password</label>
                    <input type="password" placeholder="Confirm password" required>
                </div>

                <button type="submit">Create Account</button>
            </form>

            <p class="signup">
                Already have an account?
                <a href="#login" onclick="showPage('login'); return false;">Login</a>
            </p>

        </div>
    </div>

    <script>
        // Show one page and hide the other
        function showPage(page) {
            document.getElementById('loginPage').hidden = (page !== 'login');
            document.getElementById('signupPage').hidden = (page !== 'signup');
        }

        // Open the right page if the link has #signup
        if (location.hash === '#signup') {
            showPage('signup');
        }
    </script>

</body>
</html>
