Welcome to the password-checker-. wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Password Checker | GitHub Project</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: white;
      text-align: center;
      padding: 0;
    }
    header {
      padding: 2rem;
    }
    header h1 {
      font-size: 2.5rem;
      margin-bottom: 0.5rem;
    }
    header p {
      font-size: 1.2rem;
      opacity: 0.9;
    }
    .btn {
      display: inline-block;
      padding: 12px 25px;
      margin: 20px 0;
      font-size: 1rem;
      border-radius: 25px;
      background: #ff6b6b;
      color: white;
      text-decoration: none;
      transition: 0.3s;
    }
    .btn:hover {
      background: #ff4757;
    }
    section {
      padding: 2rem;
      max-width: 800px;
      margin: auto;
    }
    .card {
      background: rgba(255,255,255,0.1);
      padding: 1.5rem;
      margin: 1rem 0;
      border-radius: 15px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }
    pre {
      background: black;
      color: #00ff99;
      text-align: left;
      padding: 1rem;
      border-radius: 8px;
      overflow-x: auto;
    }
    footer {
      padding: 1rem;
      font-size: 0.9rem;
      opacity: 0.8;
    }
  </style>
</head>
<body>
  <header>
    <h1>🔑 Password Checker</h1>
    <p>A simple Python project to check if your password has ever been leaked online.</p>
    <a href="https://github.com/Yuvaraj-sudo-max/password-checker-..git" class="btn">View on GitHub</a>
  </header>

  <section>
    <div class="card">
      <h2>📌 About the Project</h2>
      <p>This tool uses the <strong>Have I Been Pwned API</strong> to check if your password appears in known data breaches.</p>
    </div>

    <div class="card">
      <h2>⚙️ How to Use</h2>
      <pre>
# Clone the repository
git clone https://github.com/Yuvaraj-sudo-max/password-checker-..git

# Run the script
python password-checker.py yourpassword
      </pre>
    </div>

    <div class="card">
      <h2>💻 Example Output</h2>
      <pre>
Password: hello123
Oh no! This password was found 5321 times.
Choose a stronger one 🚫
      </pre>
    </div>
  </section>

  <footer>
    🚀 Created by Yuvaraj | Hosted on GitHub
  </footer>
</body>
</html>
