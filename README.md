# Study-hub
Provide important note for class 9th

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Study Hud - Class 9</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
 font-family:Arial,sans-serif;
 background:#fff;
 color:#111;
}
header{
 background:#fff;
 padding:22px 16px;
 text-align:center;
}
.logo{font-size:30px;font-weight:bold}
.logo span{color:#159447}
header p{margin-top:8px;color:#555}
nav{
 background:#159447;
 display:flex;
 justify-content:space-around;
 align-items:center;
 padding:16px 5px;
 position:sticky;
 top:0;
 z-index:10;
}
nav a{
 color:white;
 text-decoration:none;
 font-size:14px;
 font-weight:bold;
}
.hero{
 text-align:center;
 padding:45px 15px;
 background:#fff;
}
.hero h1{font-size:29px;margin-bottom:12px}
.hero p{color:#444;line-height:1.6}
.search{
 width:90%;max-width:500px;
 padding:14px;margin-top:20px;
 border:1px solid #ddd;
 border-radius:9px;
 color:#111;
}
.container{padding:20px;max-width:950px;margin:auto}
h2{margin:20px 0;font-size:23px}
.grid{
 display:grid;
 grid-template-columns:repeat(2,1fr);
 gap:13px;
}
.card{
 border:1px solid #ddd;
 border-radius:12px;
 padding:18px;
 background:white;
}
.card h3{margin-bottom:10px}
.card p{font-size:14px;color:#444;line-height:1.5}
button{
 background:#159447;
 color:white;
 border:0;
 padding:11px 17px;
 border-radius:7px;
 margin-top:13px;
 font-weight:bold;
 cursor:pointer;
}
.premium{
 margin:30px 0;
 background:#f0fff4;
 border:1px solid #159447;
 border-radius:15px;
 padding:25px;
 text-align:center;
}
.price{font-size:35px;color:#159447;font-weight:bold}
.note{
 display:none;
 border:1px solid #ddd;
 padding:20px;
 margin-top:20px;
 border-radius:12px;
 line-height:1.7;
}
.note h3{margin:15px 0 8px;color:#159447}
.note p{margin-bottom:10px}
footer{
 background:#159447;
 color:white;
 text-align:center;
 padding:22px;
 margin-top:30px;
}
section{scroll-margin-top:65px}
@media(max-width:450px){
 nav a{font-size:12px}
 .grid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header id="home">
 <div class="logo">📘 STUDY <span>HUD</span></div>
 <p>Class 9 CBSE Study Platform</p>
</header>

<nav>
 <a href="#home">HOME</a>
 <a href="#notes">NOTES</a>
 <a href="#premium">PREMIUM NOTES</a>
</nav>

<section class="hero">
 <h1>Welcome to Study Hud!</h1>
 <p>All Class 9 Notes, MCQs and Important Questions<br>
 Study Smart. Score Better!</p>
 <input class="search" id="search"
 placeholder="Search your subject or chapter..."
 oninput="searchNotes()">
</section>

<main class="container">
<section id="notes">
<h2>📚 All Subjects Notes</h2>
<div class="grid" id="noteCards">

<div class="card">
<h3>📖 English – Kaveri</h3>
<p>Chapter 1: How I Taught My Grandmother to Read</p>
<button onclick="openNote('english')">Read Notes</button>
</div>

<div class="card">
<h3>📝 Hindi – Ganga</h3>
<p>Chapter 1: दो बैलों की कथा</p>
<button onclick="openNote('hindi')">Read Notes</button>
</div>

<div class="card">
<h3>📐 Mathematics</h3>
<p>Chapter-wise Maths Notes</p>
<button onclick="alert('Notes coming soon!')">Read Notes</button>
</div>

<div class="card">
<h3>🔬 Science</h3>
<p>Chapter-wise Science Notes</p>
<button onclick="alert('Notes coming soon!')">Read Notes</button>
</div>

<div class="card">
<h3>🌍 Social Science</h3>
<p>History, Geography, Civics, Economics</p>
<button onclick="alert('Notes coming soon!')">Read Notes</button>
</div>

<div class="card">
<h3>🕉️ Sanskrit</h3>
<p>Chapter-wise Sanskrit Notes</p>
<button onclick="alert('Notes coming soon!')">Read Notes</button>
</div>

</div>

<div class="note" id="english">
<h2>English – Kaveri Chapter 1</h2>
<h3>How I Taught My Grandmother to Read</h3>
<p><b>Author:</b> Sudha Murty</p>
<h3>Summary</h3>
<p>The story highlights the importance of education and determination. An elderly grandmother decides to learn reading with the help of her granddaughter.</p>
<h3>Theme</h3>
<p>Education, hard work, determination and respect for teachers.</p>
<h3>Important Questions</h3>
<p><b>Q1. Who helped the grandmother learn?</b></p>
<p>Ans. Her granddaughter helped her learn.</p>
<p><b>Q2. What is the main message?</b></p>
<p>Ans. There is no age limit for learning.</p>
</div>

<div class="note" id="hindi">
<h2>हिंदी – गंगा पाठ 1</h2>
<h3>दो बैलों की कथा</h3>
<p><b>लेखक:</b> मुंशी प्रेमचंद</p>
<h3>सारांश</h3>
<p>यह कहानी हीरा और मोती नामक दो बैलों की मित्रता, प्रेम, साहस और स्वाभिमान को दर्शाती है।</p>
<h3>मुख्य पात्र</h3>
<p>हीरा, मोती और झूरी।</p>
<h3>महत्वपूर्ण प्रश्न</h3>
<p><b>प्रश्न 1. कहानी के दो मुख्य बैलों के नाम क्या हैं?</b></p>
<p>उत्तर: हीरा और मोती।</p>
<p><b>प्रश्न 2. कहानी के लेखक कौन हैं?</b></p>
<p>उत्तर: मुंशी प्रेमचंद।</p>
<p><b>प्रश्न 3. कहानी से क्या शिक्षा मिलती है?</b></p>
<p>उत्तर: मित्रता, स्वाभिमान और स्वतंत्रता का महत्व।</p>
</div>
</section>

<section id="premium" class="premium">
<h2>👑 Premium Notes</h2>
<p>Unlock Extra Study Material</p>
<div class="price">₹19 ONLY</div>
<p>✔ Premium Revision Notes</p>
<p>✔ Important Questions</p>
<p>✔ MCQ Practice Sets</p>
<p>✔ Exam Preparation Notes</p>
<button onclick="alert('Secure payment setup is not active yet!')">
 Get Premium ₹19
</button>
</section>
</main>

<footer>
<h3>STUDY HUD</h3>
<p>Made for Class 9 Students ❤️</p>
</footer>

<script>
function openNote(id){
 document.querySelectorAll('.note').forEach(n=>{
 n.style.display='none';
 });
 document.getElementById(id).style.display='block';
 document.getElementById(id).scrollIntoView({behavior:'smooth'});
}
function searchNotes(){
 let q=document.getElementById('search').value.toLowerCase();
 document.querySelectorAll('#noteCards .card').forEach(c=>{
 c.style.display=c.innerText.toLowerCase().includes(q)?'block':'none';
 });
}
</script>

</body>
</html>
