# EX01 Developing a Simple Webserver
## Date:

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TCP/IP Protocol Suite</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
            color: #222;
        }

        /* Header */
        header {
            background-color: #2c4052;
            color: white;
            text-align: center;
            padding: 14px;
            font-size: 26px;
            font-weight: bold;
        }

        /* Main Container */
        .container {
            width: 52%;
            max-width: 750px;
            margin: 18px auto;
            background-color: white;
            padding: 30px 16px;
            border-radius: 9px;
        }

        h3 {
            color: #3189bd;
            margin-bottom: 16px;
            font-size: 19px;
        }

        /* Table */
        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 14px;
        }

        th {
            background-color: #3498db;
            color: white;
            text-align: left;
            padding: 9px 10px;
            border: 1px solid #ccc;
        }

        td {
            padding: 9px 10px;
            border: 1px solid #ccc;
        }

        tr:nth-child(even) {
            background-color: #f1f1f1;
        }

        tr:nth-child(odd) {
            background-color: white;
        }

        /* Conclusion */
        .conclusion {
            margin-top: 16px;
        }

        .conclusion p {
            font-size: 14px;
            margin-top: 14px;
        }

        /* Footer */
        footer {
            text-align: center;
            color: #999;
            font-size: 13px;
            margin-top: 15px;
        }

        /* Responsive Design */
        @media screen and (max-width: 768px) {
            .container {
                width: 95%;
                padding: 20px 12px;
                overflow-x: auto;
            }

            table {
                font-size: 12px;
                min-width: 550px;
            }

            header {
                font-size: 21px;
            }
        }
    </style>
</head>

<body>

    <header>
        TCP/IP PROTOCOL SUITE
    </header>

    <div class="container">

        <h3>Types of TCP/IP Protocols</h3>

        <table>
            <thead>
                <tr>
                    <th>S.No</th>
                    <th>Protocol</th>
                    <th>Full Form</th>
                    <th>Purpose</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>1</td>
                    <td>HTTP</td>
                    <td>Hypertext Transfer Protocol</td>
                    <td>Transfers web pages.</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>HTTPS</td>
                    <td>Hypertext Transfer Protocol Secure</td>
                    <td>Secure web communication.</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>FTP</td>
                    <td>File Transfer Protocol</td>
                    <td>Transfers files between computers.</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>TCP</td>
                    <td>Transmission Control Protocol</td>
                    <td>Reliable data transmission.</td>
                </tr>

                <tr>
                    <td>5</td>
                    <td>IP</td>
                    <td>Internet Protocol</td>
                    <td>Addressing and routing packets.</td>
                </tr>

                <tr>
                    <td>6</td>
                    <td>UDP</td>
                    <td>User Datagram Protocol</td>
                    <td>Fast connectionless communication.</td>
                </tr>

                <tr>
                    <td>7</td>
                    <td>DNS</td>
                    <td>Domain Name System</td>
                    <td>Converts domain names into IP addresses.</td>
                </tr>

                <tr>
                    <td>8</td>
                    <td>SMTP</td>
                    <td>Simple Mail Transfer Protocol</td>
                    <td>Sends emails.</td>
                </tr>

                <tr>
                    <td>9</td>
                    <td>POP3</td>
                    <td>Post Office Protocol</td>
                    <td>Retrieves emails.</td>
                </tr>

                <tr>
                    <td>10</td>
                    <td>SSH</td>
                    <td>Secure Shell</td>
                    <td>Secure remote login.</td>
                </tr>
            </tbody>
        </table>

        <div class="conclusion">
            <h3>Conclusion</h3>

            <p>
                Thus, a simple webserver was developed successfully
                to display the different protocols in the TCP/IP
                Protocol Suite.
            </p>
        </div>

    </div>

    <footer>
        Simple Webserver Experiment
    </footer>

</body>
</html>
~~~

## OUTPUT:
<img width="1347" height="726" alt="image" src="https://github.com/user-attachments/assets/07de8c32-8415-47ac-b5f7-bab35e78f852" />
<img width="862" height="322" alt="Screenshot 2026-12-05 090709" src="https://github.com/user-attachments/assets/433d197f-ce99-4e83-b7c5-c302d4b1b3e1" />





## RESULT:
The program for implementing simple webserver is executed successfully.
