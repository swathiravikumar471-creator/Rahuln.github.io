index.php 
<?php // No processing needed here ?> 
<!DOCTYPE html> 
<html lang="en"> 
<head> 
    <meta charset="UTF-8"> 
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
    <title>Student Registration Form</title> 
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script> 
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"> 
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet"> 
    <style> 
        :root { 
            --primary: #6366f1; --primary-dark: #4f46e5; --success: #10b981; --danger: #ef4444; 
            --bg: #f8fafc; --card: #ffffff; --text: #1e293b; --muted: #64748b; --border: #e2e8f0; 
            --gradient: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%); 
        } 
        [data-theme="dark"] { 
            --bg: #0f172a; --card: #1e293b; --text: #f1f5f9; --muted: #94a3b8; --border: #334155; 
            --primary: #818cf8; --primary-dark: #6366f1; 
        } 
        * { margin: 0; padding: 0; box-sizing: border-box; } 
        body { 
            font-family: 'Poppins', sans-serif; 
            background: var(--bg); 
            color: var(--text); 
            min-height: 100vh; 
            display: flex; 
            align-items: center; 
            padding: 2rem 0; 
            transition: all 0.3s; 
        } 
        .container { 
            max-width: 650px; 
            margin: 0 auto; 
            padding: 0 1rem; 
        } 
        .card { 
            background: var(--card); 
            border-radius: 20px; 
            box-shadow: 0 20px 40px rgba(0,0,0,0.1); 
            overflow: hidden; 
            position: relative; 
        } 
        .header { 
            background: var(--gradient); 
            color: white; 
            padding: 2.5rem 2rem; 
            text-align: center; 
        } 
        .header h1 { 
            font-size: 2.2rem; 
            font-weight: 700; 
            margin-bottom: 0.5rem; 
        } 
        .header p { 
            opacity: 0.9; 
            font-size: 1.1rem; 
        } 
        .form-body { 
                    padding: 2.5rem; 
        } 
        .form-group { 
            margin-bottom: 1.5rem; 
        } 
        label { 
            display: block; 
            font-weight: 600; 
            margin-bottom: 0.5rem; 
            color: var(--text); 
        } 
        input, select, textarea { 
            width: 100%; 
            padding: 0.9rem 1rem; 
            border: 2px solid var(--border); 
            border-radius: 12px; 
            background: var(--card); 
            color: var(--text); 
            font-size: 1rem; 
            transition: all 0.3s; 
        } 
        input:focus, select:focus, textarea:focus { 
            outline: none; 
            border-color: var(--primary); 
            box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.15); 
        } 
        select { 
            cursor: pointer; 
        } 
        .submit-btn { 
            background: var(--gradient); 
            color: white; 
            padding: 1rem 2rem; 
            border: none; 
            border-radius: 12px; 
            font-size: 1.1rem; 
            font-weight: 600; 
            cursor: pointer; 
            width: 100%; 
            margin-top: 1rem; 
            transition: transform 0.2s; 
        } 
        .submit-btn:hover { 
            transform: translateY(-3px); 
        } 
        .submit-btn:disabled { 
            opacity: 0.7; 
            cursor: not-allowed; 
            transform: none; 
        } 
        .error { 
            color: var(--danger); 
            font-size: 0.9rem; 
            margin-top: 0.4rem; 
        } 
        .theme-toggle { 
            position: fixed; 
            top: 1.5rem; 
            right: 1.5rem; 
            background: rgba(255,255,255,0.2); 
            backdrop-filter: blur(10px); 
            border: none; 
                        width: 50px; 
            height: 50px; 
            border-radius: 50%; 
            font-size: 1.4rem; 
            color: white; 
            cursor: pointer; 
            z-index: 1000; 
            box-shadow: 0 4px 15px rgba(0,0,0,0.2); 
        } 
        @media (max-width: 480px) { 
            .header h1 { font-size: 1.8rem; } 
            .form-body { padding: 2rem 1.5rem; } 
        } 
    </style> 
</head> 
<body data-theme="light"> 
    <button class="theme-toggle" id="themeToggle"><i class="fas fa-moon"></i></button> 
    <div class="container"> 
        <div class="card"> 
            <div class="header"> 
                <h1><i class="fas fa-user-graduate"></i> Student Registration</h1> 
                <p>Join our academic community – Fill in your details below</p> 
            </div> 
            <div class="form-body"> 
                <form id="registrationForm"> 
                    <div class="form-group"> 
                        <label for="name"><i class="fas fa-user"></i> Full Name</label> 
                        <input type="text" id="name" name="name" required placeholder="Enter your full name"> 
                        <div class="error" id="nameError"></div> 
                    </div> 
                    <div class="form-group"> 
                        <label for="email"><i class="fas fa-envelope"></i> Email Address</label> 
                        <input type="email" id="email" name="email" required placeholder="example@college.edu"> 
                        <div class="error" id="emailError"></div> 
                    </div> 
                    <div class="form-group"> 
                        <label for="phone"><i class="fas fa-phone"></i> Phone Number</label> 
                        <input type="tel" id="phone" name="phone" required placeholder="+91 9876543210"> 
                        <div class="error" id="phoneError"></div> 
                    </div> 
                    <div class="form-group"> 
                        <label for="dob"><i class="fas fa-calendar-alt"></i> Date of Birth</label> 
                        <input type="date" id="dob" name="dob" required> 
                        <div class="error" id="dobError"></div> 
                    </div> 
                    <div class="form-group"> 
                        <label for="gender"><i class="fas fa-venus-mars"></i> Gender</label> 
                        <select id="gender" name="gender" required> 
                            <option value="">Select Gender</option> 
                            <option value="male">Male</option> 
                            <option value="female">Female</option> 
                            <option value="other">Other</option> 
                        </select> 
                        <div class="error" id="genderError"></div> 
                    </div> 
                                        <div class="form-group"> 
                        <label for="branch"><i class="fas fa-code-branch"></i> Branch</label> 
                        <select id="branch" name="branch" required> 
                            <option value="">Select Your Branch</option> 
                            <option value="CSE">Computer Science & Engineering (CSE)</option> 
                            <option value="EEE">Electrical & Electronics Engineering (EEE)</option> 
                            <option value="CE">Civil Engineering (CE)</option> 
                            <option value="ECE">Electronics & Communication Engineering (ECE)</option> 
                            <option value="ME">Mechanical Engineering (ME)</option> 
                        </select> 
                        <div class="error" id="branchError"></div> 
                    </div> 
                    <div class="form-group"> 
                        <label for="address"><i class="fas fa-home"></i> Permanent Address</label> 
                        <textarea id="address" name="address" rows="3" required placeholder="Enter your full address"></textarea> 
                        <div class="error" id="addressError"></div> 
                    </div> 
                    <button type="submit" class="submit-btn" id="submitBtn"> 
                        <i class="fas fa-paper-plane"></i> Submit Registration 
                    </button> 
                </form> 
                <div id="message"></div> 
            </div> 
        </div> 
    </div> 
    <script> 
        $(document).ready(function() { 
            // Theme Toggle 
            const $body = $('body'), $toggle = $('#themeToggle'), $icon = $toggle.find('i'); 
            const savedTheme = localStorage.getItem('theme') || 'light'; 
            $body.attr('data-theme', savedTheme); 
            $icon.removeClass('fa-moon fa-sun').addClass(savedTheme === 'light' ? 'fa-moon' : 'fa-sun'); 
            $toggle.click(function() { 
                const current = $body.attr('data-theme'); 
                const next = current === 'light' ? 'dark' : 'light'; 
                $body.attr('data-theme', next); 
                localStorage.setItem('theme', next); 
                $icon.removeClass('fa-moon fa-sun').addClass(next === 'light' ? 'fa-moon' : 'fa-sun'); 
            }); 
            // Form Submission 
            $('#registrationForm').submit(function(e) { 
                e.preventDefault(); 
                $('.error').text(''); 
                let valid = true; 
                if (!$('#name').val().trim()) { $('#nameError').text('Full name is required'); valid = false; } 
                if (!$('#email').val().match(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)) { $('#emailError').text('Enter a valid email'); valid = false; } 
                if (!$('#phone').val().match(/^[\+]?[0-9]{10,15}$/)) { $('#phoneError').text('Valid phone number required'); valid = false; } 
                if (!$('#dob').val()) { $('#dobError').text('Date of birth required'); valid = false; } 
                if (!$('#gender').val()) { $('#genderError').text('Please select gender'); valid = false; } 
                if (!$('#branch').val()) { $('#branchError').text('Please select your branch'); valid = false; } 
                if (!$('#address').val().trim()) { $('#addressError').text('Address is required'); valid = false; } 
                if (valid) { 
                    $('#submitBtn').prop('disabled', true).html('<i class="fas fa-spinner fa-spin"></i> Submitting...'); 
                    $.post('success.php', $(this).serialize(), function(res) { 
                        if (res.success) { 
                                                    window.location.href = 'success.php?' + $('#registrationForm').serialize(); 
                        } else { 
                            $('#message').html('<div class="error">Error: ' + res.message + '</div>'); 
                        } 
                    }, 'json').always(function() { 
                        $('#submitBtn').prop('disabled', false).html('<i class="fas fa-paper-plane"></i> Submit Registration'); 
                    }); 
                } 
            }); 
        }); 
    </script> 
</body> 
</html> 
success.php. 
<?php 
if ($_SERVER['REQUEST_METHOD'] === 'POST') { 
    $name = htmlspecialchars(trim($_POST['name'] ?? '')); 
    $email = htmlspecialchars(trim($_POST['email'] ?? '')); 
    $phone = htmlspecialchars(trim($_POST['phone'] ?? '')); 
    $dob = htmlspecialchars(trim($_POST['dob'] ?? '')); 
    $gender = htmlspecialchars(trim($_POST['gender'] ?? '')); 
    $branch = htmlspecialchars(trim($_POST['branch'] ?? '')); 
    $address = htmlspecialchars(trim($_POST['address'] ?? '')); 
    if (empty($name) || empty($email) || empty($branch)) { 
        echo json_encode(['success' => false, 'message' => 'Required fields missing']); 
        exit; 
    } 
    session_start(); 
    $_SESSION['student'] = compact('name','email','phone','dob','gender','branch','address'); 
    echo json_encode(['success' => true]); 
    exit; 
} 
session_start(); 
$data = $_SESSION['student'] ?? $_GET; 
unset($_SESSION['student']); 
$name = $data['name'] ?? 'Student'; 
$email = $data['email'] ?? ''; 
$phone = $data['phone'] ?? ''; 
$dob = $data['dob'] ?? ''; 
$gender = ucfirst($data['gender'] ?? ''); 
$branch = strtoupper($data['branch'] ?? ''); 
$address = $data['address'] ?? ''; 
$branchFull = [ 
    'CSE' => 'Computer Science & Engineering', 
    'EEE' => 'Electrical & Electronics Engineering', 
    'CE' => 'Civil Engineering', 
    'ECE' => 'Electronics & Communication Engineering', 
    'ME' => 'Mechanical Engineering' 
]; 
$branchName = $branchFull[$branch] ?? $branch; 
?> 
<!DOCTYPE html> 
<html lang="en"> 
<head> 
    <meta charset="UTF-8"> 
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
    <title>Registration Successful!</title> 
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet"> 
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"> 
    <style> 
        :root { --success: #10b981; --primary: #6366f1; --bg: #f8fafc; --card: #ffffff; } 
        [data-theme="dark"] { --bg: #0f172a; --card: #1e293b; } 
        body { font-family: 'Poppins', sans-serif; background: var(--bg); color: #1e293b; min-height: 100vh; display: flex; align-items: 
center; } 
        [data-theme="dark"] body { color: #f1f5f9; } 
        .container { max-width: 700px; margin: 0 auto; padding: 2rem; text-align: center; } 
        .card { background: var(--card); border-radius: 20px; padding: 3rem; box-shadow: 0 20px 40px rgba(0,0,0,0.1); } 
        .icon { font-size: 5rem; color: var(--success); margin-bottom: 1.5rem; } 
                h1 { font-size: 2.5rem; margin-bottom: 1rem; color: var(--success); } 
        .details { background: #f1f5f9; border-radius: 15px; padding: 2rem; margin: 2rem 0; text-align: left; } 
        [data-theme="dark"] .details { background: #334155; } 
        .detail-row { display: flex; justify-content: space-between; padding: 0.8rem 0; border-bottom: 1px solid #e2e8f0; } 
        [data-theme="dark"] .detail-row { border-color: #475569; } 
        .detail-row:last-child { border: none; } 
        .label { font-weight: 600; color: #475569; } 
        [data-theme="dark"] .label { color: #cbd5e1; } 
        .back-btn { 
            display: inline-block; background: var(--primary); color: white; padding: 1rem 2rem; 
            border-radius: 50px; text-decoration: none; font-weight: 600; margin-top: 2rem; 
        } 
        .back-btn:hover { background: #4f46e5; } 
    </style> 
</head> 
<body data-theme="light"> 
    <div class="container"> 
        <div class="card"> 
            <div class="icon"><i class="fas fa-check-circle"></i></div> 
            <h1>Congratulations, <?= htmlspecialchars($name) ?>!</h1> 
            <p>Your registration has been successfully completed.</p> 
            <div class="details"> 
                <div class="detail-row"><span class="label">Full Name</span><span><?= htmlspecialchars($name) ?></span></div> 
                <div class="detail-row"><span class="label">Email</span><span><?= htmlspecialchars($email) ?></span></div> 
                <div class="detail-row"><span class="label">Phone</span><span><?= htmlspecialchars($phone) ?></span></div> 
                <div class="detail-row"><span class="label">Date of Birth</span><span><?= date('d M Y', strtotime($dob)) 
?></span></div> 
                <div class="detail-row"><span class="label">Gender</span><span><?= $gender ?></span></div> 
                <div class="detail-row"><span class="label">Branch</span><span><strong><?= $branchName ?> (<?= $branch 
?>)</strong></span></div> 
                <div class="detail-row"><span class="label">Address</span><span><?= nl2br(htmlspecialchars($address)) 
?></span></div> 
            </div> 
            <a href="index.php" class="back-btn"><i class="fas fa-arrow-left"></i> Register Another Student</a> 
        </div> 
    </div> 
</body> 
</html> 
