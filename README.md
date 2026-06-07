<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Private Browser</title>

<link rel="manifest" href="manifest.json">

<meta name="theme-color" content="#1c2128">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">

<style>
*{margin:0;padding:0;box-sizing:border-box;}

body{
    background:#14171a;
    color:white;
    font-family:Segoe UI, Arial;
}

.header{
    background:#1c2128;
    padding:10px;
    display:flex;
    gap:8px;
    align-items:center;
}

button{
    border:none;
    border-radius:8px;
    padding:10px;
    cursor:pointer;
}

#address{
    flex:1;
    padding:10px;
    border:none;
    border-radius:8px;
}

.tabs{
    display:flex;
    gap:5px;
    padding:10px;
    background:#1c2128;
    overflow-x:auto;
}

.tab{
    padding:8px 12px;
    background:#2a2f36;
    border-radius:8px;
    cursor:pointer;
    white-space:nowrap;
}

.tab.active{
    background:#4a5568;
}

iframe{
    width:100%;
    height:calc(100vh - 140px);
    border:none;
}

.incognito{
    background:#0b0c0e;
}

.incognito .header,
.incognito .tabs{
    background:#111318;
}
</style>
</head>

<body>

<div class="header">
    <button id="newTab">+</button>
    <button id="incognitoBtn">🕶</button>
    <button id="downloadLog">⬇</button>

    <input id="address" placeholder="Enter site">
    <button id="go">Go</button>
</div>

<div class="tabs" id="tabs"></div>

<iframe id="view" srcdoc="<h2 style='text-align:center;font-family:sans-serif'>🕶 New Tab</h2>"></iframe>

<script>
let tabs = [];
let active = 0;

let incognito = false;
let log = [];

const tabsEl = document.getElementById("tabs");
const view = document.getElementById("view");
const address = document.getElementById("address");

function renderTabs(){
    tabsEl.innerHTML = "";

    tabs.forEach((t,i)=>{
        const el = document.createElement("div");
        el.className = "tab" + (i===active ? " active":"");
        el.textContent = incognito ? "🕶 Tab" : "Tab " + (i+1);

        el.onclick = ()=>{
            active = i;
            renderTabs();
            view.src = t.url || "about:blank";
        };

        tabsEl.appendChild(el);
    });
}

function addTab(){
    tabs.push({url:""});
    active = tabs.length-1;
    renderTabs();
    view.src = "about:blank";
}

document.getElementById("newTab").onclick = addTab;

document.getElementById("go").onclick = ()=>{
    let url = address.value.trim();
    if(!url) return;

    if(!url.startsWith("http")) url = "https://"+url;

    if(!incognito){
        tabs[active].url = url;
    } else {
        log.push({url, time:new Date().toLocaleString()});
    }

    view.src = url;
};

document.getElementById("incognitoBtn").onclick = ()=>{
    incognito = !incognito;
    document.body.classList.toggle("incognito", incognito);

    if(incognito){
        tabs = [];
        log = [];
        active = 0;
        addTab();
    }

    renderTabs();
};

document.getElementById("downloadLog").onclick = ()=>{
    if(log.length===0){
        alert("Empty log");
        return;
    }

    let text = "Incognito session log\n\n";

    log.forEach((l,i)=>{
        text += `${i+1}. ${l.url} | ${l.time}\n`;
    });

    const blob = new Blob([text],{type:"text/plain"});
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "incognito-log.txt";
    a.click();
};

addTab();

/* PWA SERVICE WORKER (всередині одного файлу через blob) */
if("serviceWorker" in navigator){
    const sw = `
    const CACHE="pwa-cache-v1";
    self.addEventListener("install",e=>{
        self.skipWaiting();
    });
    self.addEventListener("fetch",e=>{
        e.respondWith(fetch(e.request).catch(()=>caches.match(e.request)));
    });
    `;

    const blob = new Blob([sw],{type:"application/javascript"});
    const swUrl = URL.createObjectURL(blob);

    navigator.serviceWorker.register(swUrl);
}
</script>

</body>
</html># my-browser
my-browser
