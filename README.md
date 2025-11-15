<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Styled Web Page</title>

    <style>

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            background-color: #f4f4f9;
            color: #333;
        }

        main {
            max-width: 900px;
            margin: 20px auto;
            padding: 20px;
            background-color: #fff;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
            border-radius: 8px;
        }

        hr {
            border: 0;
            height: 1px;
            background: #ccc;
            margin: 20px 0;
        }
        header {
            background-color: #007bff; 
            color: white;
            padding: 20px;
            text-align: center;
            border-radius: 8px 8px 0 0;
        }

        h1 {
            margin-top: 0;
            font-size: 2.5em;
            border-bottom: 2px solid #fff;
            padding-bottom: 10px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            margin: 0 15px;
            padding: 5px 10px;
            border-radius: 5px;
            transition: background-color 0.3s;
        }

        nav a:hover {
            background-color: #0056b3;
        }

        h2 {
            color: #333;
            border-bottom: 2px solid #007bff;
            padding-bottom: 5px;
            margin-top: 25px;
        }

        q {
            font-style: italic;
            color: #007bff;
        }

        blockquote {
            background-color: #e9ecef;
            border-left: 5px solid #007bff;
            padding: 10px 20px;
            margin: 15px 0;
            font-style: italic;
        }

        ul {
            list-style-type: square;
            padding-left: 20px;
        }

        ol {
            padding-left: 20px;
        }

        img {
            display: block;
            max-width: 100%;
            height: auto;
            border: 5px solid #007bff;
            border-radius: 8px;
            margin: 20px auto; 
        }

        figure {
            margin: 0;
            font-size: 0.9em;
            color: #666;
            text-align: center;
        }

        audio {
            display: block;
            width: 100%;
            margin: 15px 0;
        }
        
        figcaption {
            text-align: center;
            font-size: 0.9em;
            color: #666;
            margin-top: -10px; 
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        thead tr {
            background-color: #007bff;
            color: white;
        }

        th, td {
            padding: 12px 15px;
            text-align: left;
            border: 1px solid #ddd;
        }

        tbody tr:nth-child(even) {
            background-color: #f2f2f2;
        }

        tbody tr:hover {
            background-color: #e9e9e9;
        }

        main > section:nth-of-type(3) { 
            display: flex;
            gap: 20px;
            margin-bottom: 20px;
            flex-wrap: wrap; 
        }

        article {
            flex: 3;
            padding: 15px;
            border: 1px solid #ccc;
            border-radius: 5px;
            min-width: 300px;
        }

        aside {
            flex: 1;
            background-color: #ffc107;
            padding: 15px;
            border-radius: 5px;
            color: #333;
            font-size: 0.9em;
            min-width: 150px;
        }

        form {
            padding: 15px;
            border: 1px solid #ccc;
            border-radius: 5px;
            background-color: #f9f9f9;
        }

        fieldset {
            border: 1px solid #007bff;
            padding: 20px;
            border-radius: 5px;
            margin: 0;
        }

        label {
            display: block;
            margin-bottom: 10px;
            font-weight: bold;
        }

        input[type="text"], textarea {
            width: 100%;
            padding: 10px;
            margin-top: 5px;
            margin-bottom: 15px;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box;
        }

        button {
            background-color: #28a745; 
            color: white;
            padding: 10px 15px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.3s;
        }

        button:hover {
            background-color: #1e7e34;
        }

        output {
            display: block;
            margin-top: 10px;
            color: #28a745;
            font-weight: bold;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px;
            font-size: 0.8em;
            border-radius: 0 0 8px 8px;
            margin-top: 20px;
        }
        
    </style>
</head>
<body>
    <header>
        <h1 class="x">My First Web Page in HTML</h1>
        <p><strong>By:</strong> RWABUNEZA Nick</p>
        <nav>
            <a href="#about">About</a>
        </nav>
    </header>
    
    <main>
        <p>By the names of RWABUNEZA Nick i study in BTEC G11 IT in KING DAVID ACADEMY</p>
        <P>I like IT because in the coming days,<br>Technology will take over everything meaning tech will be used in everything </P>
        <hr>

        <h2>In the Text Formatting Tags They Are All Below</h2>
        <p><b><q>Technology</q></b> is used in many things in our <i>life</i> like;</p>
        <p><u>ordering</u> food,<blockquote>directing</blockquote> someone using <small>google maps</small> and <strong>chatting</strong><sub>with</sub><sup>others</sup>.</p>
        <p>the br and the hr is used to separate sentences </p>
        <hr>
        
        <h2>The 3 Websites I Like</h2>
        <section>
            <ul>
                <li>ChatGPT</li>
                <li>Google Gemini</li>
                <li>Monkey Type</li>
            </ul>
        </section>
        <hr>
        
        <h2 class="x">The Programming Languages I Like Are:</h2>
        <ol>
            <li>C++</li>
            <li>Java</li>
            <li>HTML</li>
            <li>Python</li>
            <li>CSS</li>
        </ol>
        <hr>
        
        <h2 class="x">The Image and Multimedia</h2>
        <img src="15.jpg" alt="my image">
        <figure>This is my image </figure><br>

        <audio controls>
            <source src="sample.mp3" type="audio/mpeg">
            Your browser does not support the audio element.
        </audio>
        <figcaption>A sample audio</figcaption>
        <hr>

        <section>
            <h2 class="x">Table</h2>
            <table>
                <caption>My Subject Grades</caption>
                <thead>
                    <tr><th>Subject Name </th> <th>Mark</th> <th>Teacher</th></tr>
                </thead>
                <tbody>
                    <tr><td>Web Development</td><td>90</td><td>T.U</td></tr>
                    <tr><td>Programming</td><td>95</td><td>I.D</td></tr>
                </tbody>
            </table>
        </section>

        <section>
            <article>
                <h3>Article Content</h3>
                <p>This section is for your main blog post, news story, or detailed information about a topic. It's the core content area of this part of the page.</p>
            </article>
            <aside>
                <h3>Sidebar</h3>
                <p>This is supplementary information or ads, separated from the main article content.</p>
            </aside>
        </section>

        <section class="x">
            <h2>Form</h2>
            <form>
                <fieldset>
                    <legend>Contact Information</legend>
                    <label>Full Name: <input type="text"></label><br>
                    <label>Email: <input type="text"></label><br>
                    <label>Message:<br><textarea rows="4" cols="25"></textarea></label><br>
                    <output>Done!</output><br>
                    <button type="submit">Submit</button>
                </fieldset>
            </form>
        </section>
    </main>
    <hr>
    
    <footer>
        <p>&copy; A small website | Designed by RWABUNEZA Nick</p>
    </footer>
</body>
</html>
