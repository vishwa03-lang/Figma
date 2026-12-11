# Ex09 Event Registration Web Application
## Date: 7/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Campus Events</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 30px;
            background: #f1f3f8;
            color: #20202a;
            font-family: Arial, sans-serif;
        }

        h1 {
            margin: 0 0 24px;
            text-align: center;
        }

        .screens {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 24px;
        }

        .screen {
            position: relative;
            width: 360px;
            height: 640px;
            overflow: hidden;
            padding: 28px;
            border: 8px solid #222;
            border-radius: 28px;
            background: linear-gradient(160deg, #f9d5ef, #d9f3eb);
            box-shadow: 0 8px 24px #0002;
        }

        .screen-label {
            position: absolute;
            top: 12px;
            right: 18px;
            color: #555;
            font-size: 12px;
        }

        .welcome {
            display: flex;
            flex-direction: column;
            justify-content: center;
            background: linear-gradient(145deg, #a9f0ce, #f5c7ed);
            text-align: center;
        }

        .welcome h2 {
            font-size: 38px;
        }

        .welcome p {
            font-size: 18px;
            line-height: 1.5;
        }

        .button-link,
        button {
            display: inline-block;
            padding: 13px 20px;
            border: 0;
            border-radius: 10px;
            background: #4b168f;
            color: white;
            font-size: 16px;
            text-align: center;
            text-decoration: none;
            cursor: pointer;
        }

        .events h2,
        .registration h2 {
            margin: 32px 0 24px;
            font-size: 26px;
        }

        .event-list {
            display: grid;
            gap: 12px;
            margin-top: 36px;
        }

        .event {
            padding: 13px;
            border-radius: 12px;
            background: #d681dd;
            font-size: 17px;
            font-style: italic;
        }

        .event:nth-child(even) {
            margin-left: 18px;
            background: #f3b6e8;
        }

        .registration {
            background: linear-gradient(160deg, #a9f0ce, #e8d6fa);
        }

        .registration form {
            display: grid;
            gap: 16px;
            margin-top: 28px;
        }

        label {
            display: grid;
            gap: 6px;
            font-weight: bold;
        }

        input,
        select {
            width: 100%;
            min-height: 42px;
            padding: 9px;
            border: 1px solid #777;
            border-radius: 7px;
            background: white;
            font-size: 15px;
        }

        .registration button {
            justify-self: end;
            margin-top: 6px;
            background: #1644bd;
        }

        .thank-you {
            display: flex;
            flex-direction: column;
            justify-content: center;
            background: #fff0fb;
        }

        .thank-you h2 {
            margin: 0 0 36px;
            color: #df0db0;
            font-size: 42px;
            font-style: italic;
        }

        .thank-you h3 {
            color: #a53030;
            font-size: 24px;
        }

        .contact {
            line-height: 1.9;
            overflow-wrap: anywhere;
        }

        @media (max-width: 500px) {
            body {
                padding: 16px;
            }

            .screen {
                width: min(360px, 100%);
            }
        }
    </style>
</head>

<body>
    <h1>Campus Event App</h1>

    <main class="screens">
        <section class="screen welcome" id="screen1">
            <span class="screen-label">Screen 1</span>
            <h2>Campus Events</h2>
            <p>Find an event, register, and get ready to join in.</p>
            <a class="button-link" href="#screen2">Explore events</a>
        </section>

        <section class="screen events" id="screen2">
            <span class="screen-label">Screen 2</span>
            <h2>Events</h2>

            <div class="event-list">
                <div class="event">Solo Singing</div>
                <div class="event">Dancing</div>
                <div class="event">Fashion Walk</div>
                <div class="event">Hero &amp; Heroine Day</div>
                <div class="event">Retro Day</div>
                <div class="event">Sports Events</div>
                <div class="event">Track Events</div>
            </div>

            <p><a href="#screen3">Go to registration</a></p>
        </section>

        <section class="screen registration" id="screen3">
            <span class="screen-label">Screen 3</span>
            <h2>Event Registration Form</h2>

            <form action="#screen4">
                <label>
                    Name
                    <input type="text" name="name" required>
                </label>

                <label>
                    Gender
                    <select name="gender" required>
                        <option value="">Choose an option</option>
                        <option>Female</option>
                        <option>Male</option>
                        <option>Prefer not to say</option>
                    </select>
                </label>

                <label>
                    Register number
                    <input type="text" name="register-number" required>
                </label>

                <label>
                    Phone number
                    <input type="tel" name="phone" required>
                </label>

                <label>
                    Department
                    <input type="text" name="department" required>
                </label>

                <button type="submit">Register</button>
            </form>
        </section>

        <section class="screen thank-you" id="screen4">
            <span class="screen-label">Screen 4</span>
            <h2>Thank You!</h2>
            <h3>Contact</h3>

            <div class="contact">
                <strong>Student Name</strong><br>
                student@example.com<br>
                0000000000
            </div>
        </section>
    </main>
</body>
</html>
```
## OUTPUT:
![alt text](<Screenshot 2026-12-09 232301.png>)
![alt text](<Screenshot 2026-12-09 232333.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
