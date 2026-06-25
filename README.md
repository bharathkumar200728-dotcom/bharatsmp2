<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Academic Book Management System</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:#0f172a;
    color:white;
    overflow-x:hidden;
}

/* Animated Background */
body::before{
    content:'';
    position:fixed;
    width:200%;
    height:200%;
    background:
    radial-gradient(circle,#3b82f620 2px,transparent 2px);
    background-size:50px 50px;
    animation:moveBg 15s linear infinite;
    z-index:-1;
}

@keyframes moveBg{
    from{transform:translate(0,0);}
    to{transform:translate(-50px,-50px);}
}

header{
    text-align:center;
    padding:25px;
    background:#111827;
    box-shadow:0 0 15px #3b82f6;
}

header h1{
    color:#60a5fa;
    animation:glow 2s infinite alternate;
}

@keyframes glow{
    from{ text-shadow:0 0 10px #3b82f6; }
    to{ text-shadow:0 0 25px #60a5fa; }
}

.container{
    width:90%;
    margin:30px auto;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:#1e293b;
    padding:25px;
    border-radius:15px;
    text-align:center;
    transition:.4s;
    animation:slideUp 1s ease;
}

.card:hover{
    transform:translateY(-10px) scale(1.03);
    box-shadow:0 0 20px #3b82f6;
}

.card h2{
    color:#60a5fa;
}

.count{
    font-size:35px;
    margin-top:15px;
    font-weight:bold;
}

@keyframes slideUp{
    from{
        opacity:0;
        transform:translateY(50px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

.form-section{
    margin-top:40px;
    background:#1e293b;
    padding:25px;
    border-radius:15px;
}

.form-section h2{
    color:#60a5fa;
    margin-bottom:15px;
}

input,select{
    width:100%;
    padding:12px;
    margin:10px 0;
    border:none;
    border-radius:8px;
    background:#334155;
    color:white;
}

button{
    background:#2563eb;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:8px;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    background:#3b82f6;
    transform:scale(1.05);
}

table{
    width:100%;
    margin-top:30px;
    border-collapse:collapse;
    background:#1e293b;
    border-radius:10px;
    overflow:hidden;
}

th{
    background:#2563eb;
    padding:15px;
}

td{
    padding:12px;
    text-align:center;
    border-bottom:1px solid #334155;
}

tr:hover{
    background:#334155;
}

footer{
    text-align:center;
    padding:20px;
    margin-top:40px;
    color:#94a3b8;
}
</style>
</head>

<body>

<header>
    <h1>📚 Academic Book Distribution Management</h1>
</header>

<div class="container">

    <div class="cards">
        <div class="card">
            <h2>Books Sold</h2>
            <div class="count" id="soldCount">0</div>
        </div>

        <div class="card">
            <h2>Students Pending</h2>
            <div class="count" id="pendingStudents">0</div>
        </div>

        <div class="card">
            <h2>Books To Deliver</h2>
            <div class="count" id="deliveryCount">0</div>
        </div>
    </div>

    <div class="form-section">
        <h2>Add New Record</h2>

        <input type="text" id="studentName" placeholder="Student Name">

        <input type="text" id="bookName" placeholder="Book Name">

        <select id="status">
            <option value="Sold">Sold</option>
            <option value="Pending">Student Yet To Receive</option>
            <option value="Delivery">Need Delivery</option>
        </select>

        <button onclick="addRecord()">Add Record</button>
    </div>

    <table>
        <thead>
            <tr>
                <th>Student Name</th>
                <th>Book Name</th>
                <th>Status</th>
            </tr>
        </thead>

        <tbody id="recordTable">
        </tbody>
    </table>

</div>

<footer>
    Academic Year Book Record Management System
</footer>

<script>

let sold = 0;
let pending = 0;
let delivery = 0;

function addRecord(){

    let student =
    document.getElementById("studentName").value;

    let book =
    document.getElementById("bookName").value;

    let status =
    document.getElementById("status").value;

    if(student==="" || book===""){
        alert("Please fill all fields");
        return;
    }

    let row = `
    <tr>
        <td>${student}</td>
        <td>${book}</td>
        <td>${status}</td>
    </tr>`;

    document.getElementById("recordTable")
    .innerHTML += row;

    if(status==="Sold"){
        sold++;
    }
    else if(status==="Pending"){
        pending++;
    }
    else{
        delivery++;
    }

    document.getElementById("soldCount")
    .innerText = sold;

    document.getElementById("pendingStudents")
    .innerText = pending;

    document.getElementById("deliveryCount")
    .innerText = delivery;

    document.getElementById("studentName").value="";
    document.getElementById("bookName").value="";
}

</script>

</body>
</html>
