<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>สมัครสมาชิก - BAOBAOCARGO</title>

    <style>
        * {
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            margin: 0;
            background-color: #f5f6f8;
            color: #333;
        }

        /* ส่วนหัวเว็บไซต์ */
        header {
            background-color: white;
            padding: 20px 7%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 8px #ddd;
        }

        .logo {
            color: #2185a5;
            font-size: 20px;
            font-weight: bold;
        }

        .menu {
            font-size: 28px;
            border: 1px solid #ddd;
            padding: 5px 15px;
            cursor: pointer;
        }

        /* กล่องสมัครสมาชิก */
        .container {
            max-width: 750px;
            margin: 25px auto;
            padding: 30px;
            background-color: white;
            border-radius: 5px;
            box-shadow: 0 2px 10px #eee;
        }

        h2 {
            margin-bottom: 8px;
            font-size: 27px;
        }

        p {
            margin-bottom: 20px;
        }

        /* ช่องกรอกข้อมูล */
        input[type="text"],
        input[type="email"],
        input[type="tel"],
        input[type="password"] {
            width: 100%;
            padding: 12px;
            margin-bottom: 20px;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 15px;
        }

        input:focus {
            outline: none;
            border-color: #2185a5;
        }

        /* เงื่อนไข */
        .terms {
            margin: 5px 0 20px;
            font-size: 15px;
        }

        .terms input {
            width: 17px;
            height: 17px;
            vertical-align: middle;
        }

        /* CAPTCHA จำลองหน้าตา */
        .captcha {
            width: 315px;
            max-width: 100%;
            border: 1px solid #ccc;
            padding: 15px;
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 30px;
            background: #fafafa;
        }

        .captcha input {
            width: 25px;
            height: 25px;
        }

        /* ปุ่ม */
        .buttons {
            border-top: 1px solid #ddd;
            padding-top: 20px;
            display: flex;
            justify-content: space-between;
        }

        button {
            padding: 10px 18px;
            border: 1px solid #ccc;
            background: white;
            cursor: pointer;
            font-size: 15px;
        }

        .register {
            background-color: #168bb5;
            color: white;
            border: none;
        }

        .register:hover {
            background-color: #116e91;
        }

        button:hover {
            opacity: 0.85;
        }

        @media (max-width: 600px) {
            .container {
                margin: 15px;
                padding: 20px;
            }

            header {
                padding: 15px 20px;
            }
        }
    </style>
</head>

<body>

    <header>
        <div class="logo">♟ BAOBAOCARGO</div>
        <div class="menu">☰</div>
    </header>

    <div class="container">

        <h2>สมัครสมาชิก</h2>
        <p>กรอกแบบฟอร์มด้านล่างเพื่อสร้างบัญชีผู้ใช้ใหม่</p>

        <form id="registerForm">

            <input type="text" id="firstname"
                placeholder="ชื่อ" required>

            <input type="text" id="lastname"
                placeholder="นามสกุล" required>

            <input type="tel" id="phone"
                placeholder="เบอร์โทร" required>

            <input type="text" id="referral"
                placeholder="รหัสผู้แนะนำ (ถ้ามี)">

            <br>

            <input type="email" id="email"
                placeholder="อีเมล์" required>

            <input type="password" id="password"
                placeholder="รหัสผ่าน" required>

            <input type="password" id="confirmPassword"
                placeholder="ยืนยันรหัสผ่าน" required>

            <div class="terms">
                <input type="checkbox" id="terms" required>
                คุณต้องยอมรับเงื่อนไข เพื่อสมัครสมาชิก
            </div>

            <div class="captcha">
                <input type="checkbox" id="captcha" required>
                <span>ฉันไม่ใช่โปรแกรมอัตโนมัติ</span>
            </div>

            <div class="buttons">
                <button type="button"
                    onclick="location.href='#'">
                    เข้าสู่ระบบ
                </button>

                <button type="submit" class="register">
                    สมัครสมาชิก
                </button>
            </div>

        </form>
    </div>

    <script>
        document.getElementById("registerForm")
        .addEventListener("submit", function(event) {

            event.preventDefault();

            let password =
                document.getElementById("password").value;

            let confirmPassword =
                document.getElementById("confirmPassword").value;

            if (password !== confirmPassword) {
                alert("รหัสผ่านไม่ตรงกัน กรุณาลองใหม่");
                return;
            }

            alert("สมัครสมาชิกสำเร็จ!");

        });
    </script>

</body>
</html>
**
