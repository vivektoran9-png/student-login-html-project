# student-login-html-project
!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Details</title>
  <style>
    body {
      display: flex;
      justify-content: center;   /* Horizontal center */
      align-items: center;       /* Vertical center */
      height: 100vh;             /* Full screen height */
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #f9f9f9;
    }
    .container {
      text-align: center;
      border: 1px solid #ccc;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      background-color: #fff;
    }
    h1 {
      background-color: brown;
      color: white;
      padding: 10px;
      border-radius: 5px;
    }
    input, button {
      margin: 8px;
      padding: 8px;
      width: 80%;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Students Details</h1>
    <form>
      <label for="StName">Student Name:</label><br>
      <input type="text" id="StName" name="StName" required><br><br>

      <label for="Age">Age:</label><br>
      <input type="number" id="Age" name="Age" required><br><br>

      <label for="course">Course:</label><br>
      <input list="courses" id="course" name="course" required>
      <datalist id="courses">
        <option value="CSE">
        <option value="ECE">
        <option value="Civil">
        <option value="Mechanical">
        <option value="IT">
      </datalist><br><br>

      <button type="submit">Submit</button>
      <button type="reset">Clear</button>
    </form>
  </div>
</body>
</html>
