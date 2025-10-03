# Task-6
##  Task 6:Create a Contact Form and Validate Inputs Using JavaScript
### Contact Form with validation
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Contact Form</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      padding: 2rem;
    }

    .form-container {
      max-width: 500px;
      margin: auto;
      background: white;
      padding: 2rem;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    h2 {
      text-align: center;
      margin-bottom: 1rem;
    }

    label {
      display: block;
      margin-top: 1rem;
    }

    input, textarea {
      width: 100%;
      padding: 0.8rem;
      margin-top: 0.5rem;
      border: 1px solid #ccc;
      border-radius: 4px;
    }

    .error {
      color: red;
      font-size: 0.9rem;
      margin-top: 0.3rem;
    }

    button {
      margin-top: 1.5rem;
      padding: 0.8rem;
      width: 100%;
      background: #0078d4;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }

    button:hover {
      background: #005fa3;
    }

    .success {
      color: green;
      text-align: center;
      margin-top: 1rem;
    }
  </style>
</head>
<body>
  <div class="form-container">
    <h2>Contact Me</h2>
    <form id="contactForm">
      <label for="name">Name:</label>
      <input type="text" id="name" />
      <div class="error" id="nameError"></div>

      <label for="email">Email:</label>
      <input type="email" id="email" />
      <div class="error" id="emailError"></div>

      <label for="message">Message:</label>
      <textarea id="message" rows="5"></textarea>
      <div class="error" id="messageError"></div>

      <button type="submit">Send</button>
      <div class="success" id="successMessage"></div>
    </form>
  </div>

  <script>
    const form = document.getElementById('contactForm');
    const name = document.getElementById('name');
    const email = document.getElementById('email');
    const message = document.getElementById('message');

    const nameError = document.getElementById('nameError');
    const emailError = document.getElementById('emailError');
    const messageError = document.getElementById('messageError');
    const successMessage = document.getElementById('successMessage');

    form.addEventListener('submit', function(e) {
      e.preventDefault();

      let valid = true;
      nameError.textContent = '';
      emailError.textContent = '';
      messageError.textContent = '';
      successMessage.textContent = '';

      if (name.value.trim() === '') {
        nameError.textContent = 'Name is required.';
        valid = false;
      }

      if (email.value.trim() === '') {
        emailError.textContent = 'Email is required.';
        valid = false;
      } else if (!/^\S+@\S+\.\S+$/.test(email.value)) {
        emailError.textContent = 'Enter a valid email.';
        valid = false;
      }

      if (message.value.trim() === '') {
        messageError.textContent = 'Message cannot be empty.';
        valid = false;
      }

      if (valid) {
        successMessage.textContent = 'Message sent successfully!';
        form.reset();
      }
    });
  </script>
</body>
</html>
```
