<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ArtemShake — кибербезопасность и Python</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&family=Press+Start+2P&display=swap">
<script>document.documentElement.className="js"</script>
<style>
:root{
  --bg:#000; --ink:#EDEDED; --muted:#808080; --green:#4ADE80;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
  color-scheme:dark;
}
html{scroll-padding-top:env(safe-area-inset-top,0px);background:#000}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 16px/1.8 "JetBrains Mono",ui-monospace,Menlo,Consolas,"Courier New",monospace;overflow-x:hidden}
#fx{position:fixed;inset:0;width:100%;height:100%;z-index:50;pointer-events:none}
main{max-width:640px;margin:0 auto;padding:96px 24px 80px;position:relative;z-index:1}

h1{display:block;text-align:center;margin:0 0 56px;font-family:"Press Start 2P","Courier New",monospace;font-weight:400;font-size:40px;line-height:1.4;letter-spacing:.06em;color:#fff;-webkit-font-smoothing:none;text-rendering:optimizeSpeed}
@media (min-width:700px){h1{font-size:56px}}
.js h1{opacity:0;transform:scale(1.08);filter:blur(6px);transition:opacity 1s cubic-bezier(.2,.7,.2,1),transform 1s cubic-bezier(.2,.7,.2,1),filter 1s cubic-bezier(.2,.7,.2,1)}
.js h1.in{opacity:1;transform:none;filter:none}

.body{margin:0}
.js .body>*{opacity:0;transform:translateY(8px);transition:opacity .5s ease,transform .5s cubic-bezier(.2,.7,.2,1)}
.js .body>.on{opacity:1;transform:none}
.cmd{margin:0 0 4px}
.cmd::before{content:"$ ";color:var(--green);font-weight:700}
.out{margin:0 0 28px;padding-left:20px;color:var(--ink)}
.out a{margin-right:14px}
a{color:var(--green);text-underline-offset:4px}
a:hover{background:var(--green);color:#000;text-decoration:none}
a:focus-visible{outline:2px solid var(--green);outline-offset:3px}
.m{color:var(--muted)}
.n{color:#ffb02e;font-weight:700}

@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important}
  .js h1,.js .body>*{opacity:1;transform:none;filter:none}
}
</style>
</head>
<body>
<canvas id="fx" aria-hidden="true"></canvas>
<main>
  <h1 id="name" aria-label="ArtemShake">Artem<br>Shake</h1>

  <div class="body" id="body">
    <p class="cmd">whoami</p>
    <p class="out">ArtemShake — кибербезопасность, Python, машинное обучение, ESP32, социальные и коммерческие стартапы</p>

    <p class="cmd">cat stack.txt</p>
    <p class="out">Python · C++ · NumPy · YOLO · Cellpose · Pentest · OSINT · Burp Suite · Nmap · Linux</p>

    <p class="cmd">ls startups/</p>
    <p class="out">
      <b class="n">blood-analyser</b> <span class="m">— медицинский софт для выявления рака крови</span><br>
      <b class="n">ghost-recon</b> <span class="m">— OSINT-инструмент на основе парсинга и фильтрации данных</span><br>
      <b class="n">UP!</b> <span class="m">— платформа для продвижения стартапов</span>
    </p>

    <p class="cmd">contact</p>
    <p class="out">
      <a href="https://www.instagram.com/artemshake_/" target="_blank" rel="noopener">instagram</a>
      <a href="https://twitch.tv/zapekankagh0ul" target="_blank" rel="noopener">twitch</a>
      <a href="https://steamcommunity.com/profiles/76561199887938815" target="_blank" rel="noopener">steam</a>
      <a href="https://www.tiktok.com/@zapekanka_memegod" target="_blank" rel="noopener">tiktok</a>
    </p>
  </div>
</main>

<script>
(function(){
  var reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  var name = document.getElementById("name"), body = document.getElementById("body"), main = document.querySelector("main");
  if (reduce) return;

  /* everything is drawn on a small buffer and scaled up, so all effects share one pixel grid */
  var P = 6, W, H, lw, lh;
  var cv = document.getElementById("fx"), ctx = cv.getContext("2d");
  var lo = document.createElement("canvas"), lx = lo.getContext("2d");
  function size(){
    W = cv.width = innerWidth; H = cv.height = innerHeight;
    lw = lo.width = Math.ceil(W/P); lh = lo.height = Math.ceil(H/P);
  }
  size(); addEventListener("resize", size);

  var parts = [], rings = [], glows = [], flash = 0, charge = null, last = 0, pending = 0;
  function R(a,b){ return a + Math.random()*(b-a); }
  function pick(a){ return a[Math.floor(Math.random()*a.length)]; }
  function rect(x,y,w,h){ lx.fillRect(Math.round(x), Math.round(y), w, h); }

  var SMOKE = ["#262626","#333333","#424242"], SPARK = ["#fff4b0","#ffd24a","#ff8a2a"], CHUNK = ["#1d1d1d","#3b2a20","#5a5a5a"];
  function fireColor(t){
    if (t < .12) return "#fff7d6";
    if (t < .30) return "#ffe066";
    if (t < .50) return "#ffb02e";
    if (t < .70) return "#f2641a";
    if (t < .85) return "#b8341a";
    return "#5a2a22";
  }

  function boom(x, y, sc, delay){
    x /= P; y /= P;
    var i, a, s;
    glows.push({x:x,y:y,t:-delay,life:.9,r:70*sc});
    rings.push({x:x,y:y,t:-delay,life:.55,max:95*sc});
    for (i=0;i<Math.round(34*sc);i++){            /* smoke, behind the fire, appears a bit later */
      a = R(0,6.283); s = R(4,18)*sc;
      parts.push({k:0,x:x+Math.cos(a)*R(0,8)*sc,y:y+Math.sin(a)*R(0,8)*sc,vx:Math.cos(a)*s,vy:Math.sin(a)*s-4,
        age:0,life:R(1.4,2.2),d:delay+R(.12,.45),z:sc,c:pick(SMOKE)});
    }
    for (i=0;i<Math.round(70*sc);i++){            /* fireball */
      a = R(0,6.283); s = R(10,60)*sc;
      parts.push({k:1,x:x+Math.cos(a)*R(0,6)*sc,y:y+Math.sin(a)*R(0,6)*sc,vx:Math.cos(a)*s,vy:Math.sin(a)*s,
        age:0,life:R(.55,1.1),d:delay,z:sc});
    }
    for (i=0;i<Math.round(16*sc);i++){            /* chunks */
      a = R(0,6.283); s = R(30,75)*sc;
      parts.push({k:3,x:x,y:y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-20,age:0,life:R(.9,1.5),d:delay,z:Math.random()<.4?3:2,c:pick(CHUNK)});
    }
    for (i=0;i<Math.round(60*sc);i++){            /* sparks with trails */
      a = R(0,6.283); s = R(50,150)*sc;
      parts.push({k:2,x:x,y:y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-25,age:0,life:R(.7,1.4),d:delay,c:pick(SPARK),h:[]});
    }
  }

  function typeBody(){
    var kids = [].slice.call(body.children), i = 0;
    (function next(){
      if (i >= kids.length) return;
      var el = kids[i++];
      el.classList.add("on");
      if (!el.classList.contains("cmd")) return setTimeout(next, 260);
      var txt = el.getAttribute("data-t") || el.textContent; el.setAttribute("data-t", txt); el.textContent = "";
      var c = 0;
      (function ty(){ el.textContent = txt.slice(0, ++c); if (c < txt.length) setTimeout(ty, 38); else setTimeout(next, 200); })();
    })();
  }

  function shake(){
    var t0 = performance.now();
    (function s(n){
      var e = n - t0;
      if (e < 700){ var k = Math.pow(1 - e/700, 2)*14; main.style.transform = "translate("+((Math.random()*2-1)*k)+"px,"+((Math.random()*2-1)*k)+"px)"; requestAnimationFrame(s); }
      else main.style.transform = "";
    })(t0);
  }

  function frame(now){
    var dt = Math.max(0, Math.min((now-last)/1000, .05)); last = now;
    lx.clearRect(0,0,lw,lh);
    var i;

    /* glow */
    glows = glows.filter(function(g){ return g.t < g.life; });
    glows.forEach(function(g){
      g.t += dt; if (g.t < 0) return;
      var k = g.t/g.life, r = g.r*(.5 + .5*Math.min(1,k*3));
      var gr = lx.createRadialGradient(g.x,g.y,0,g.x,g.y,r);
      var al = .6*Math.pow(1-k,2);
      gr.addColorStop(0,"rgba(255,190,80,"+al+")"); gr.addColorStop(.5,"rgba(255,110,30,"+(al*.5)+")"); gr.addColorStop(1,"rgba(255,80,20,0)");
      lx.fillStyle = gr; lx.fillRect(g.x-r,g.y-r,r*2,r*2);
    });

    /* shockwave ring made of single pixels */
    rings = rings.filter(function(r){ return r.t < r.life; });
    rings.forEach(function(r){
      r.t += dt; if (r.t < 0) return;
      var k = r.t/r.life, rad = r.max*(1 - Math.pow(1-k,3));
      lx.fillStyle = "rgba(255,244,214,"+(1-k)+")";
      var n = Math.max(12, Math.floor(rad*6.283/1.5));
      for (i=0;i<n;i++){ var a = i/n*6.283; rect(r.x+Math.cos(a)*rad, r.y+Math.sin(a)*rad, 2, 2); }
    });

    /* particles, drawn in layers: smoke, fire, chunks, sparks */
    parts = parts.filter(function(p){ return p.age < p.life; });
    [0,1,3,2].forEach(function(kind){
      parts.forEach(function(p){
        if (p.k !== kind) return;
        if (p.d > 0){ p.d -= dt; return; }
        p.age += dt;
        var t = p.age/p.life, dr;
        if (kind === 0){ dr = Math.pow(.25,dt); p.vx = p.vx*dr + R(-3,3)*dt; p.vy = p.vy*dr - 9*dt; }
        else if (kind === 1){ dr = Math.pow(.05,dt); p.vx *= dr; p.vy = p.vy*dr - 16*dt; }
        else { dr = Math.pow(kind === 3 ? .5 : .35,dt); p.vx *= dr; p.vy = p.vy*dr + 110*dt; }
        p.x += p.vx*dt; p.y += p.vy*dt;

        if (kind === 0){
          var s0 = Math.round((4 + t*6)*p.z);
          lx.globalAlpha = Math.sin(Math.PI*t)*.55; lx.fillStyle = p.c;
          rect(p.x - s0/2, p.y - s0/2, s0, s0);
        } else if (kind === 1){
          var s1 = Math.max(1, Math.round((2 + t*5)*p.z));
          lx.globalAlpha = t < .6 ? 1 : Math.max(0, 1 - (t-.6)/.4); lx.fillStyle = fireColor(t);
          rect(p.x - s1/2, p.y - s1/2, s1, s1);
        } else if (kind === 3){
          lx.globalAlpha = t < .7 ? 1 : Math.max(0, 1 - (t-.7)/.3);
          lx.fillStyle = p.c; rect(p.x, p.y, p.z, p.z);
          lx.fillStyle = "#ff8a2a"; rect(p.x, p.y, 1, 1);
        } else {
          p.h.push([p.x,p.y]); if (p.h.length > 5) p.h.shift();
          lx.fillStyle = p.c;
          for (var j=0;j<p.h.length;j++){
            lx.globalAlpha = Math.max(0, (1 - t)*(j+1)/p.h.length);
            rect(p.h[j][0], p.h[j][1], 1, 1);
          }
        }
      });
    });
    lx.globalAlpha = 1;

    /* ignition: a bright pixel grows and pulses right before the blast */
    if (charge){
      charge.t += dt;
      var cx = charge.x/P, cy = charge.y/P, k = Math.min(1, charge.t/charge.dur), cs = 1 + Math.floor(k*5);
      lx.fillStyle = (Math.floor(charge.t*14) % 2) ? "#ffffff" : "#ffd24a";
      rect(cx - cs/2, cy - cs/2, cs, cs);
      lx.fillStyle = "#ff8a2a";
      for (i=0;i<4;i++){ var ang = i*1.5708 + charge.t*6, rr = cs + 2 + k*3; rect(cx + Math.cos(ang)*rr, cy + Math.sin(ang)*rr, 1, 1); }
      if (charge.t >= charge.dur){
        var bx = charge.x, by = charge.y; charge = null;
        flash = .85; shake();
        boom(bx, by, 1, 0);
        boom(bx + R(-90,90), by + R(-50,50), .5, .10);
        boom(bx + R(-110,110), by + R(-60,60), .45, .20);
        boom(bx + R(-110,110), by + R(-60,60), .4, .32);
        setTimeout(function(){ name.classList.add("in"); }, 450);
        setTimeout(typeBody, 1000);
      }
    }

    ctx.clearRect(0,0,W,H);
    ctx.imageSmoothingEnabled = false;
    ctx.drawImage(lo, 0,0,lw,lh, 0,0,lw*P,lh*P);
    if (flash > 0){ ctx.fillStyle = "rgba(255,255,255,"+flash+")"; ctx.fillRect(0,0,W,H); flash -= dt*3; }

    if (charge || parts.length || rings.length || glows.length || flash > 0) requestAnimationFrame(frame);
    else ctx.clearRect(0,0,W,H);
  }

  setTimeout(function(){
    var r = name.getBoundingClientRect();
    charge = {x:r.left + r.width/2, y:r.top + r.height/2, t:0, dur:.02};
    last = performance.now();
    requestAnimationFrame(frame);
  }, 0);
})();
</script>
</body>
</html>
