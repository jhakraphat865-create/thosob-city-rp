# thosob-city-rp
THOSOB CITY RP Browser Game

<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>THOSOB CITY RP</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#8bb5cc;font-family:Arial;color:white}
canvas{display:block}
#hud{position:fixed;top:12px;left:12px;padding:12px 16px;background:#101820e8;border:1px solid #637b8c;border-radius:12px;z-index:2}
#hud b{font-size:17px;letter-spacing:1px}
#hud small{display:block;color:#a9c6d6;margin-top:5px}
#help{position:fixed;right:12px;top:12px;background:#101820bb;padding:9px;border-radius:9px;font-size:11px}
#stick{position:fixed;bottom:25px;left:25px;width:115px;height:115px;border-radius:50%;background:#ffffff35;border:2px solid #ffffff80;z-index:3;touch-action:none}
#knob{position:absolute;width:45px;height:45px;left:33px;top:33px;background:#fff9;border-radius:50%}
#look{position:fixed;right:0;bottom:0;width:55%;height:55%;z-index:1;touch-action:none}
#status{position:fixed;bottom:12px;right:12px;background:#101820cc;padding:9px;border-radius:8px;font-size:11px}
</style>
<script type="importmap">
{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.180.0/build/three.module.js"}}
</script>
</head>
<body>
<div id="hud">
<b>THOSOB CITY RP</b>
<small>THAILAND • OPEN WORLD</small>
<small id="job">ประชาชน | เขตกรุงเทพฯ</small>
</div>
<div id="help">ลากด้านขวาเพื่อหมุนกล้อง<br>ใช้จอยสติ๊กเพื่อเดิน</div>
<div id="stick"><div id="knob"></div></div>
<div id="look"></div>
<div id="status">CITY DEVELOPMENT 01</div>

<script type="module">
import * as THREE from 'three';

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x9bc4d8);
scene.fog=new THREE.Fog(0x9bc4d8,65,240);

const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,500);
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff,0x596b55,2));

const sun=new THREE.DirectionalLight(0xffffff,2.2);
sun.position.set(-40,80,30);
sun.castShadow=true;
sun.shadow.mapSize.set(1024,1024);
scene.add(sun);

function box(x,y,z,w,h,d,color){
 const m=new THREE.Mesh(
  new THREE.BoxGeometry(w,h,d),
  new THREE.MeshStandardMaterial({color,roughness:.85})
 );
 m.position.set(x,y,z);
 m.castShadow=true;
 m.receiveShadow=true;
 scene.add(m);
 return m;
}

// พื้นเมือง
const ground=new THREE.Mesh(
 new THREE.PlaneGeometry(300,300),
 new THREE.MeshStandardMaterial({color:0x647e58})
);
ground.rotation.x=-Math.PI/2;
ground.receiveShadow=true;
scene.add(ground);

// ถนนหลัก
box(0,.04,0,22,.12,280,0x303238);

// เส้นแบ่งถนน
for(let z=-130;z<140;z+=12){
 box(0,.12,z,.22,.025,5,0xf5e9c8);
}

// ทางเท้าสองฝั่ง
for(const side of [-1,1]){
 box(side*13,.18,0,3,.35,280,0xb8b6a9);
 box(side*15,.05,0,1,.1,280,0x777d79);
}

// อาคารและร้านค้า
const colors=[0xd0c4ad,0xa7b4bd,0x8f9e9f,0xe0d9ca,0x8c999e];

for(let z=-120;z<130;z+=14){
 for(const side of [-1,1]){
  const x=side*(20+Math.random()*4);
  const w=8+Math.random()*4;
  const h=8+Math.random()*38;
  const d=10+Math.random()*5;

  box(x,h/2,z,w,h,d,colors[Math.floor(Math.random()*colors.length)]);

  // หน้าต่างอาคาร
  for(let y=3;y<h-1;y+=3.5){
   for(let a=-w/2+1;a<w/2-1;a+=2.5){
    box(x+a,y,z+d/2+.04,1.3,1.5,.08,0x78a9bd);
   }
  }

  // หลังคา
  box(x,h+.25,z,w+.3,.5,d+.3,0x606a70);

  // ป้ายร้านค้าระดับถนน
  if(h<18){
   box(x,3,z+d/2+.12,w*.75,1.1,.15,0x245b69);
  }
 }
}

// ต้นไม้สองฝั่ง
for(let z=-125;z<130;z+=12){
 for(const side of [-1,1]){
  const x=side*16;
  box(x,1.5,z,.45,3,.45,0x76543a);
  const leaves=new THREE.Mesh(
   new THREE.SphereGeometry(1.8,8,8),
   new THREE.MeshStandardMaterial({color:0x397c49})
  );
  leaves.position.set(x,4,z);
  leaves.castShadow=true;
  scene.add(leaves);
 }
}

// เสาไฟถนน
for(let z=-120;z<130;z+=25){
 for(const side of [-1,1]){
  const x=side*10;
  box(x,3,z,.18,6,.18,0x424b51);
  box(x-side*1.2,6,z,2.5,.12,.12,0x424b51);
  box(x-side*2.3,5.85,z,.5,.18,.5,0xffe5a5);
 }
}

// ตัวละครผู้เล่น
const player=new THREE.Group();
const body=new THREE.Mesh(
 new THREE.CapsuleGeometry(.48,.85,4,8),
 new THREE.MeshStandardMaterial({color:0x233b58})
);
body.position.y=1.05;
body.castShadow=true;
player.add(body);

const head=new THREE.Mesh(
 new THREE.SphereGeometry(.32,16,16),
 new THREE.MeshStandardMaterial({color:0xc58e6b})
);
head.position.y=2;
player.add(head);
scene.add(player);

let angle=0;
let joyX=0,joyY=0;
let keys={};
let dragging=false,lastX=0;

addEventListener('keydown',e=>keys[e.key.toLowerCase()]=true);
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);

// จอยสติ๊กมือถือ
const stick=document.getElementById('stick');
const knob=document.getElementById('knob');

stick.addEventListener('pointerdown',e=>{
 stick.setPointerCapture(e.pointerId);
 moveJoy(e);
});
stick.addEventListener('pointermove',e=>{
 if(stick.hasPointerCapture(e.pointerId))moveJoy(e);
});
function moveJoy(e){
 const r=stick.getBoundingClientRect();
 let x=e.clientX-(r.left+r.width/2);
 let y=e.clientY-(r.top+r.height/2);
 const len=Math.hypot(x,y);
 if(len>35){x=x/len*35;y=y/len*35}
 joyX=x/35;
 joyY=y/35;
 knob.style.transform=`translate(${x}px,${y}px)`;
}
function resetJoy(){
 joyX=0;joyY=0;
 knob.style.transform='translate(0,0)';
}
stick.addEventListener('pointerup',resetJoy);
stick.addEventListener('pointercancel',resetJoy);

// หมุนกล้อง
const look=document.getElementById('look');
look.addEventListener('pointerdown',e=>{
 dragging=true;lastX=e.clientX;
 look.setPointerCapture(e.pointerId);
});
look.addEventListener('pointermove',e=>{
 if(dragging){
  angle-=(e.clientX-lastX)*.008;
  lastX=e.clientX;
 }
});
look.addEventListener('pointerup',()=>dragging=false);
look.addEventListener('pointercancel',()=>dragging=false);

const clock=new THREE.Clock();

function animate(){
 requestAnimationFrame(animate);
 const dt=Math.min(clock.getDelta(),.04);
 let forward=joyY;
 let sideways=joyX;

 if(keys['w']||keys['arrowup'])forward=-1;
 if(keys['s']||keys['arrowdown'])forward=1;
 if(keys['a']||keys['arrowleft'])sideways=-1;
 if(keys['d']||keys['arrowright'])sideways=1;

 const speed=9*dt;
 player.position.x+=(-Math.sin(angle)*forward+Math.cos(angle)*sideways)*speed;
 player.position.z+=(-Math.cos(angle)*forward-Math.sin(angle)*sideways)*speed;

 player.position.x=THREE.MathUtils.clamp(player.position.x,-9,9);
 player.position.z=THREE.MathUtils.clamp(player.position.z,-135,135);

 const target=new THREE.Vector3(
  player.position.x+Math.sin(angle)*7,
  player.position.y+4,
  player.position.z+Math.cos(angle)*7
 );
 camera.position.lerp(target,.12);
 camera.lookAt(player.position.x,player.position.y+1,player.position.z);

 renderer.render(scene,camera);
}
animate();

addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>

