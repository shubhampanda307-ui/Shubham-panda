<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Top Guru - Free Study Platform</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#1e3c72">

<style>
body{font-family:Arial;margin:0;background:#f4f6f9;text-align:center}
header{background:#1e3c72;color:white;padding:20px}
.card{background:white;margin:20px auto;padding:15px;
width:95%;max-width:600px;border-radius:10px;
box-shadow:0 4px 10px rgba(0,0,0,0.1)}
button{padding:6px 12px;background:#1e3c72;color:white;
border:none;border-radius:5px;cursor:pointer;margin:3px}
button:hover{background:#00b4db}
input,select{padding:8px;margin:5px;width:80%}
#adminPanel{display:none;background:#ddd;padding:15px;margin-top:20px}
.category{background:#eef;margin:10px;padding:10px;border-radius:8px}
footer{background:#1e3c72;color:white;padding:10px;margin-top:30px}
</style>
</head>

<body>

<header>
<h1>Top Guru</h1>
<p>Free Class 12 Science Study Platform</p>
</header>

<div id="content"></div>

<hr>
<h3>Admin Login</h3>
<input type="email" id="email" placeholder="Admin Email"><br>
<input type="password" id="password" placeholder="Password"><br>
<button onclick="login()">Login</button>

<div id="adminPanel">
<h3>Upload PDF</h3>

<select id="subject">
<option>Biology</option>
<option>Physics</option>
<option>Chemistry</option>
<option>Mathematics</option>
</select><br>

<select id="category">
<option>NCERT Books</option>
<option>Handwritten Notes</option>
<option>Important Questions</option>
<option>Previous Year Papers</option>
</select><br>

<input type="file" id="file"><br>
<button onclick="uploadPDF()">Upload</button>
</div>

<footer>
© 2026 Top Guru | Free Education for All
</footer>

<script type="module">

// 🔥 PASTE YOUR FIREBASE CONFIG BELOW
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import { getAuth, signInWithEmailAndPassword } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-auth.js";
import { getFirestore, collection, addDoc, getDocs } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";
import { getStorage, ref, uploadBytes, getDownloadURL } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-storage.js";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_BUCKET",
  messagingSenderId: "YOUR_ID",
  appId: "YOUR_APP_ID"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth();
const db = getFirestore();
const storage = getStorage();

window.login = async function(){
let email=document.getElementById("email").value;
let password=document.getElementById("password").value;
try{
await signInWithEmailAndPassword(auth,email,password);
document.getElementById("adminPanel").style.display="block";
alert("Admin Login Successful");
}catch(e){
alert("Login Failed");
}
}

window.uploadPDF = async function(){
let subject=document.getElementById("subject").value;
let category=document.getElementById("category").value;
let file=document.getElementById("file").files[0];
if(!file){alert("Select File");return;}

let storageRef=ref(storage,subject+"/"+category+"/"+file.name);
await uploadBytes(storageRef,file);
let url=await getDownloadURL(storageRef);

await addDoc(collection(db,"materials"),{
subject,category,name:file.name,url
});

alert("Uploaded Successfully");
loadData();
}

async function loadData(){
let snapshot=await getDocs(collection(db,"materials"));
let html="";
snapshot.forEach(doc=>{
let data=doc.data();
html+=`
<div class="card">
<h3>${data.subject}</h3>
<div class="category">
<b>${data.category}</b><br>
${data.name}<br>
<a href="${data.url}" download="${data.name}">
<button>Download PDF</button>
</a>
</div>
</div>`;
});
document.getElementById("content").innerHTML=html;
}

loadData();

</script>

<script>
// 🔥 PWA Service Worker (Auto Generated)
if ('serviceWorker' in navigator) {

const swCode = `
const CACHE_NAME = 'topguru-cache-v1';
self.addEventListener('install', event => {
event.waitUntil(
caches.open(CACHE_NAME)
.then(cache => cache.addAll(['./']))
);
});
self.addEventListener('fetch', event => {
event.respondWith(
caches.match(event.request)
.then(response => response || fetch(event.request))
);
});
`;

const blob = new Blob([swCode], { type: 'text/javascript' });
const swUrl = URL.createObjectURL(blob);
navigator.serviceWorker.register(swUrl);
}
</script>

</body>
</html>
