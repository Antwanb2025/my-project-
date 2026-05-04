<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Resume</title>

    <style>
        body {
            background-color: #f0f4f8;        /* Background color */
            font-family: Arial, sans-serif;  /* Font */
            margin: 20px;
        }

        .header {
            text-align: center;               /* Center name & contact */
            position: relative;
            background-color: #dbe9f4;
            padding: 20px;
        }

        .header img {
            position: absolute;               /* Top-right image */
            top: 20px;
            right: 20px;
            width: 120px;
            height: 120px;
        }

        h1 {
            font-family: "Georgia", serif;    /* Different font */
        }

        h2 {
            font-family: "Verdana", sans-serif;
            color: #333;
        }

        table {
            border-collapse: collapse;
            width: 80%;
        }

        table, th, td {
            border: 1px solid black;
            padding: 8px;
        }

        th {
            background-color: #cce0ff;
        }
    </style>
</head>

<body>

    <!-- Name, contact, image -->
    <div class="header">
        <h1>Antwan Brown Jr.</h1>
        <p>
            Email: antwanb2025@gmail.com | Phone: 843-694-3816 <br>
            <a href="https://instagram/___.twan">Facebook</a> |
            <a href="https://twitter.com/@Antwan3710">Twitter</a> |

        <img src="IMG_2197.jpeg" alt="My Photo">
    </div>

    <hr> <!-- Horizontal line -->

    <!-- Resume Content -->
    <h2>Education</h2>
    <p>I am currently studying computer programming and web development.</p>

    <h2>Skills</h2>
    <ul>
        <li>HTML & CSS</li>
        <li>C++ Programming</li>
        <li>Problem Solving</li>
        <li>customer service</li>
    </ul>

    <h2>Experience</h2>
    <ol>
        <li>Student Programmer</li>
        <li>Class Projects</li>
        <li>website designing</li>
    </ol>

    <h2>Courses Taken</h2>
    <table>
        <tr>
            <th>Course</th>
            <th>Semester</th>
        </tr>
        <tr>
            <td>Intro to Programming</td>
            <td>Fall</td>
        </tr>
        <tr>
            <td>Web Development</td>
            <td>Spring</td>
        </tr>
        <tr>
            <td>Data Structures</td>
            <td>Fall</td>
        </tr>
    </table>

</body>
</html>
