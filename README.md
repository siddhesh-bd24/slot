# Ex04 Slot Time Table
## Date:04.12.26

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
## HTML CODE (`timetable.html`)
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Timetable</title>
<style>
  :root {
    color-scheme: light;
    --bg: #f5f3ff;
    --text: #1f2937;
    --head-bg: #6d28d9;
    --head-text: #ffffff;
    --cell-bg: #ede9fe;
    --free-bg: #d1fae5;
    --free-text: #065f46;
    --lunch-bg: #fde68a;
    --lunch-text: #78350f;
    --border: #7c3aed;
    --code-bg: #ffffff;
    box-sizing: border-box;
    padding-top: env(safe-area-inset-top, 0px);
    padding-bottom: env(safe-area-inset-bottom, 0px);
  }
  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      color-scheme: dark;
      --bg: #1e1b2e;
      --text: #e5e7eb;
      --head-bg: #7c3aed;
      --head-text: #ffffff;
      --cell-bg: #2e2a47;
      --free-bg: #134e4a;
      --free-text: #a7f3d0;
      --lunch-bg: #78350f;
      --lunch-text: #fde68a;
      --border: #8b5cf6;
      --code-bg: #26223b;
    }
  }
  body { background: var(--bg); color: var(--text); font-family: Arial, Helvetica, sans-serif; margin: 0; padding: 16px; text-align: center; }
  h3 { color: var(--head-bg); margin: 12px 0 20px; }
  .wrap { overflow-x: auto; max-width: 100%; }
  table { margin: 0 auto 24px; border-collapse: separate; border-spacing: 2px; border: 4px solid var(--border); }
  th, td { padding: 8px 12px; border: 1px solid var(--border); }
  th { background: var(--head-bg); color: var(--head-text); }
  td { background: var(--cell-bg); }
  td.free { background: var(--free-bg); color: var(--free-text); }
  td.lunch { background: var(--lunch-bg); color: var(--lunch-text); font-weight: bold; }
  .subjects td { background: var(--code-bg); }
</style>
</head>
<body>
  <h3>SLOT TIME TABLE - SIDDHESH.B.D ( 26014090 )</h3>

  <div class="wrap">
  <table>
    <tr>
      <th>Day</th><th>8-10</th><th>10-12</th><th>12-1</th><th>1-3</th><th>3-5</th>
    </tr>
    <tr>
      <th>MONDAY</th>
      <td class="free">FREE SLOT</td>
      <td>WEB APP</td>
      <td class="lunch" rowspan="6">L<br>U<br>N<br>C<br>H</td>
      <td>PYTHON</td>
      <td class="free">FREE SLOT</td>
    </tr>
    <tr>
      <th>TUESDAY</th>
      <td class="free">FREE SLOT</td>
      <td>STATISTICS</td>
      <td>ENGLISH</td>
      <td class="free">FREE SLOT</td>
    </tr>
    <tr>
      <th>WEDNESDAY</th>
      <td class="free">FREE SLOT</td>
      <td class="free">FREE SLOT</td>
      <td>MENTOR</td>
      <td class="free">FREE SLOT</td>
    </tr>
    <tr>
      <th>THURSDAY</th>
      <td>MACHINE</td>
      <td>STATISTICS</td>
      <td>ENGLISH</td>
      <td class="free">FREE SLOT</td>
    </tr>
    <tr>
      <th>FRIDAY</th>
      <td>MACHINE</td>
      <td>PYTHON</td>
      <td>C PROGRAM</td>
      <td class="free">FREE SLOT</td>
    </tr>
    <tr>
      <th>SATURDAY</th>
      <td>STATISTICS</td>
      <td>C PROGRAM</td>
      <td class="free">FREE SLOT</td>
      <td>WEB APP</td>
    </tr>
  </table>
  </div>

  <div class="wrap">
  <table class="subjects">
    <tr><th>S.NO</th><th>SUBJECT CODE</th><th>SUBJECT NAME</th></tr>
    <tr><th>1.</th><td>4S3-1</td><td>PYTHON PROGRAMMING</td></tr>
    <tr><th>2.</th><td>4V1-2</td><td>COMMUNICATION ENGLISH</td></tr>
    <tr><th>3.</th><td>4I3-1</td><td>INTRODUCTION TO MACHINE LEARNING</td></tr>
    <tr><th>4.</th><td>4L1-1</td><td>FUNDAMENTALS OF C PROGRAMMING</td></tr>
    <tr><th>5.</th><td>4M3-1</td><td>STATISTICS AND NUMERICAL METHODS</td></tr>
    <tr><th>6.</th><td>6J1-1</td><td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td></tr>
  </table>
  </div>
</body>
</html>
```

## OUTPUT

<img width="1207" height="682" alt="Screenshot 2026-12-04 130337" src="https://github.com/user-attachments/assets/c8b44aad-7401-4625-840b-82a3c2ccdb4c" />




## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
