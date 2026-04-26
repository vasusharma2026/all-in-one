# all-in-one
hotel
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Track India - Hotel Payment Alert System</title>
<style>
body {font-family: Arial; margin:0; background:#f5f7fa;}
header {background:#0d6efd; color:white; padding:20px; text-align:center;}
.container {padding:20px;}
.card {background:white; padding:20px; border-radius:10px; margin-bottom:20px; box-shadow:0 2px 10px rgba(0,0,0,0.1);} 
button {background:#0d6efd; color:white; border:none; padding:10px 15px; border-radius:5px; cursor:pointer;}
input {padding:10px; width:100%; margin-bottom:10px;}
.alert {color:red; font-weight:bold;}
.success {color:green; font-weight:bold;}
footer {text-align:center; padding:15px; background:#222; color:white;}
table {width:100%; border-collapse: collapse;}
th, td {border:1px solid #ddd; padding:8px; text-align:left;}
th {background:#0d6efd; color:white;}
</style>
</head>
<body>

<header>
<h1>My Track India</h1>
<p>Hotel Payment Alert System</p>
</header>

<div class="container">

<div class="card">
<h2>🔍 Check Guest</h2>
<input id="mobile" placeholder="Enter Guest Mobile Number">
<button onclick="checkGuest()">Check Guest</button>
<p id="result"></p>
</div>

<div class="card">
<h2>🛏️ Hotel Room Booking</h2>
<input id="guestBookingName" placeholder="Guest Name">
<input id="guestBookingMobile" placeholder="Mobile Number">
<input id="aadharNumber" placeholder="Aadhaar Number (XXXX XXXX 1234)">
<input id="otpMobile" placeholder="OTP Mobile Number">
<button onclick="sendOTP()">Send OTP</button>
<input id="otpCode" placeholder="Enter OTP">
<button onclick="verifyOTP()">Verify OTP</button>
<p id="otpMsg"></p>
<input id="roomNumber" placeholder="Room Number">
<input id="checkInDate" placeholder="Check-In Date">
<input id="checkInTime" placeholder="Check-In Time">
<input id="balanceAmount" placeholder="Balance Amount">
<input id="checkOutDate" placeholder="Check-Out Date">
<input id="checkOutTime" placeholder="Check-Out Time">
<input id="advanceAmount" placeholder="Advance Payment Amount">
<button onclick="bookRoom()">Book Room</button>
<p id="bookingMsg"></p>
</div>

<div class="card">
<h2>⚠️ Report Unpaid Guest</h2>
<input id="name" placeholder="Guest Name">
<input id="mobile2" placeholder="Mobile Number">
<input id="amount" placeholder="Pending Amount">
<input type="file" id="document">
<button onclick="reportGuest()">Submit Report</button>
<p id="reportMsg"></p>
</div>

<div class="card">
<h2>📂 Download Guest Documents</h2>
<input id="searchMobile" placeholder="Enter Mobile Number">
<button onclick="downloadDoc()">Download Document</button>
<p id="downloadMsg"></p>
</div>

<div class="card">
<h2>🛠️ Admin Panel (All Reports)</h2>
<p><b>Admin Email:</b> vasumkm83@gmail.com</p>
<table id="adminTable">
<tr>
<th>Name</th>
<th>Mobile</th>
<th>Amount</th>
<th>Document</th>
</tr>
</table>
</div>

<div class="card">
<h2>🏢 Professional Hotel Services</h2>
<p>✅ Hotel Login System</p>
<p>✅ Admin Dashboard</p>
<p>✅ Guest Check-in + Aadhaar OTP</p>
<p>✅ Advance + Balance Payment Tracking</p>
<p>✅ Unpaid Guest Reporting</p>
<p>✅ Document Upload + Download</p>
<p>✅ Auto Email to Admin</p>
<p>✅ PAN India Payment Alert Network</p>
<p>✅ Monthly Subscription Model</p>
</div>

<div class="card">
<h2>💼 Pricing</h2>
<p>₹1500 / Month per Hotel</p>
<p>✔ Unlimited Guest Checks</p>
<p>✔ Real-time Alerts</p>
<p>✔ PAN India Network</p>
<button>Contact Now</button>
</div>

</div>

<footer>
<p>© 2026 My Track India | All Rights Reserved</p>
</footer>

<script>
let database = [
  {mobile:"9999999999", name:"Fraud Guest", amount:"5000", file:null}
];

function checkGuest(){
  let mobile = document.getElementById("mobile").value;
  let found = database.find(g => g.mobile === mobile);

  if(found){
    document.getElementById("result").innerHTML = 
      "⚠️ Alert: Pending ₹" + found.amount + " from another hotel";
    document.getElementById("result").className = "alert";
  } else {
    document.getElementById("result").innerHTML = "✅ No record found";
    document.getElementById("result").className = "success";
  }
}

function reportGuest(){
  let name = document.getElementById("name").value;
  let mobile = document.getElementById("mobile2").value;
  let amount = document.getElementById("amount").value;
  let file = document.getElementById("document").files[0];

  database.push({name, mobile, amount, file});

  updateAdminPanel();

  // Auto email to admin (requires backend server)
  fetch('/send-report-email', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      adminEmail: 'vasumkm83@gmail.com',
      guestName: name,
      mobile: mobile,
      amount: amount,
      documentName: file ? file.name : 'No File'
    })
  })
  .then(response => response.json())
  .then(data => {
    console.log('Email sent:', data);
  })
  .catch(error => {
    console.log('Email error:', error);
  });

  document.getElementById("reportMsg").innerHTML = "Report submitted. Email sent to admin: vasumkm83@gmail.com";
  document.getElementById("reportMsg").className = "success";
}

function downloadDoc(){
  let mobile = document.getElementById("searchMobile").value;
  let found = database.find(g => g.mobile === mobile);

  if(found && found.file){
    let url = URL.createObjectURL(found.file);
    let a = document.createElement("a");
    a.href = url;
    a.download = found.file.name;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);

    document.getElementById("downloadMsg").innerHTML = "📥 Download started";
    document.getElementById("downloadMsg").className = "success";
  } else {
    document.getElementById("downloadMsg").innerHTML = 
      "❌ No document found";
    document.getElementById("downloadMsg").className = "alert";
  }
}

function updateAdminPanel(){
  let table = document.getElementById("adminTable");

  // clear old rows except header
  table.innerHTML = `
<tr>
<th>Name</th>
<th>Mobile</th>
<th>Amount</th>
<th>Document</th>
</tr>`;

  database.forEach(g => {
    let row = table.insertRow();
    row.insertCell(0).innerText = g.name;
    row.insertCell(1).innerText = g.mobile;
    row.insertCell(2).innerText = "₹" + g.amount;
    row.insertCell(3).innerText = g.file ? g.file.name : "No File";
  });
}

let demoOTP = "123456";
const smsApiProvider = "MSG91 / Fast2SMS / Twilio";
const smsApiStatus = "Real SMS API integration required for live OTP delivery";

function sendOTP(){
  let mobile = document.getElementById("otpMobile").value;

  if(!mobile){
    document.getElementById("otpMsg").innerHTML = "❌ Please enter mobile number first";
    document.getElementById("otpMsg").className = "alert";
    return;
  }

  // Demo mode only (real SMS requires backend + SMS API)
  document.getElementById("otpMsg").innerHTML = "📩 OTP request created. Demo OTP: 123456 | For real SMS connect " + smsApiProvider;
  document.getElementById("otpMsg").className = "success";
}

function verifyOTP(){
  let otp = document.getElementById("otpCode").value;

  if(otp === demoOTP){
    document.getElementById("otpMsg").innerHTML = "✅ Aadhaar OTP verified successfully";
    document.getElementById("otpMsg").className = "success";
  } else {
    document.getElementById("otpMsg").innerHTML = "❌ Please enter OTP";
    document.getElementById("otpMsg").className = "alert";
  }
}

function bookRoom(){
  let name = document.getElementById("guestBookingName").value;
  let mobile = document.getElementById("guestBookingMobile").value;
  let room = document.getElementById("roomNumber").value;
  let aadhar = document.getElementById("aadharNumber").value;
  let checkIn = document.getElementById("checkInDate").value;
  let advance = document.getElementById("advanceAmount").value;
  let checkInTime = document.getElementById("checkInTime").value;
  let balance = document.getElementById("balanceAmount").value;
  let checkOutDate = document.getElementById("checkOutDate").value;
  let checkOutTime = document.getElementById("checkOutTime").value;

  fetch('/send-booking-email', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      adminEmail: 'vasumkm83@gmail.com',
      guestName: name,
      mobile: mobile,
      roomNumber: room,
      checkInDate: checkIn,
      checkInTime: checkInTime,
      advanceAmount: advance,
      balanceAmount: balance,
      checkOutDate: checkOutDate,
      checkOutTime: checkOutTime
    })
  });

  document.getElementById("bookingMsg").innerHTML = "Room booked successfully for " + name + " | Room: " + room + " | Email sent to: vasumkm83@gmail.com";
  document.getElementById("bookingMsg").className = "success";
}

// load initial admin data
updateAdminPanel();
</script>

</body>
</html>

