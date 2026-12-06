
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0,user-scalable=no">
<title>STACK DRIVE: OPEN WORLD</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#87ceeb;font-family:Arial;color:white}
#game{width:100vw;height:100vh;display:block}
#hud{position:absolute;top:12px;left:12px;right:12px;display:flex;justify-content:space-between;pointer-events:none}
.panel{background:#101820dd;padding:12px 16px;border-radius:12px;font-weight:bold}
#speed{font-size:25px;color:#ffd54a}
#controls{position:absolute;bottom:20px;left:0;right:0;display:flex;justify-content:space-between;padding:0 20px}
.group{display:flex;gap:12px;align-items:end}
button{width:65px;height:65px;border:2px solid #ffffff99;border-radius:17px;background:#101820dd;color:white;font-size:25px;font-weight:bold;touch-action:none}
button:active{background:#e49b21}
#accelerate{height:85px;background:#a65c18dd}
#brake{height:70px}
#notice{position:absolute;top:75px;left:0;right:0;text-align:center;color:white;text-shadow:0 2px 4px black;font-weight:bold}
</style>
</head>
<body>
<div id="hud">
 <div class="panel">🏎️ STACK DRIVE</div>
 <div class="panel"><span id="speed">0</span> KM/H</div>
</div>
<div id="notice">OPEN WORLD • FREE DRIVE</div>
<canvas id="game"></canvas>
<div id="controls">
 <div class="group">
  <button id="left">◀</button>
  <button id="right">▶</button>
 </div>
 <div class="group">
  <button id="brake">▼</button>
  <button id="accelerate">▲</button>
 </div>
</div>

<script type="importmap">
{
 "imports":{
  "three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"
 }
}
</script>

<script type="module">
import * as THREE from 'three';

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x87ceeb);
scene.fog=new THREE.Fog(0x87ceeb,100,450);

const camera=new THREE.PerspectiveCamera(
 65,innerWidth/innerHeight,0.1,1000
);

const renderer=new THREE.WebGLRenderer({
 canvas:document.getElementById('game'),
 antialias:true
});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;

scene.add(new THREE.HemisphereLight(0xffffff,0x557744,2));

const sun=new THREE.DirectionalLight(0xffffff,2);
sun.position.set(-50,100,50);
sun.castShadow=true;
scene.add(sun);

// Materials
const grassMat=new THREE.MeshStandardMaterial({color:0x397d37});
const roadMat=new THREE.MeshStandardMaterial({color:0x30343a});
const lineMat=new THREE.MeshStandardMaterial({color:0xffffff});
const darkMat=new THREE.MeshStandardMaterial({color:0x111111});
const glassMat=new THREE.MeshStandardMaterial({
 color:0x173b55,metalness:0.5,roughness:0.2
});

// Ground
const ground=new THREE.Mesh(
 new THREE.PlaneGeometry(1000,1000),grassMat
);
ground.rotation.x=-Math.PI/2;
ground.position.y=-0.12;
ground.receiveShadow=true;
scene.add(ground);

// Road
const road=new THREE.Mesh(
 new THREE.PlaneGeometry(14,1000),roadMat
);
road.rotation.x=-Math.PI/2;
road.position.y=0;
scene.add(road);

// Road edges
for(let x of [-7,7]){
 const edge=new THREE.Mesh(
  new THREE.BoxGeometry(0.25,0.04,1000),
  lineMat
 );
 edge.position.set(x,0.04,0);
 scene.add(edge);
}

// Road centre markings
for(let z=-490;z<500;z+=15){
 const dash=new THREE.Mesh(
  new THREE.BoxGeometry(0.22,0.04,7),
  lineMat
 );
 dash.position.set(0,0.05,z);
 scene.add(dash);
}

// Car
const car=new THREE.Group();
scene.add(car);

const body=new THREE.Mesh(
 new THREE.BoxGeometry(2.2,0.65,4.3),
 new THREE.MeshStandardMaterial({
  color:0xc51e25,metalness:0.65,roughness:0.25
 })
);
body.position.y=0.85;
body.castShadow=true;
car.add(body);

// Car bonnet
const bonnet=new THREE.Mesh(
 new THREE.BoxGeometry(2,0.22,1.1),
 new THREE.MeshStandardMaterial({color:0xf02d31,metalness:0.5})
);
bonnet.position.set(0,1.18,-1.45);
car.add(bonnet);

// Cabin
const cabin=new THREE.Mesh(
 new THREE.BoxGeometry(1.65,0.75,1.9),
 glassMat
);
cabin.position.set(0,1.48,0.35);
car.add(cabin);

// Roof
const roof=new THREE.Mesh(
 new THREE.BoxGeometry(1.55,0.12,1.65),
 new THREE.MeshStandardMaterial({color:0xb91b20})
);
roof.position.set(0,1.9,0.35);
car.add(roof);

// Wheels
const wheels=[];
for(const x of [-1.13,1.13]){
 for(const z of [-1.35,1.35]){
  const wheel=new THREE.Mesh(
   new THREE.CylinderGeometry(0.43,0.43,0.3,24),
   darkMat
  );
  wheel.rotation.z=Math.PI/2;
  wheel.position.set(x,0.5,z);
  wheel.castShadow=true;
  car.add(wheel);
  wheels.push(wheel);
 }
}

// Lights
for(const x of [-0.72,0.72]){
 const light=new THREE.Mesh(
  new THREE.BoxGeometry(0.38,0.18,0.08),
  new THREE.MeshBasicMaterial({color:0xffffff})
 );
 light.position.set(x,0.92,-2.17);
 car.add(light);
}

// Trees
function makeTree(x,z){
 const tree=new THREE.Group();
 const trunk=new THREE.Mesh(
  new THREE.CylinderGeometry(0.25,0.35,3,8),
  new THREE.MeshStandardMaterial({color:0x704323})
 );
 trunk.position.y=1.5;
 tree.add(trunk);

 const leaves=new THREE.Mesh(
  new THREE.ConeGeometry(1.8,4.5,9),
  new THREE.MeshStandardMaterial({color:0x176b32})
 );
 leaves.position.y=4;
 tree.add(leaves);
 tree.position.set(x,0,z);
 scene.add(tree);
}
for(let z=-480;z<500;z+=18){
 makeTree(-13-Math.random()*20,z);
 makeTree(13+Math.random()*20,z);
}

// Mountains in the distance
for(let i=0;i<25;i++){
 const mountain=new THREE.Mesh(
  new THREE.ConeGeometry(18+Math.random()*20,
   35+Math.random()*35,5),
  new THREE.MeshStandardMaterial({color:0x55735d})
 );
 mountain.position.set(
  (Math.random()>0.5?1:-1)*(70+Math.random()*150),
  12,
  -400+Math.random()*800
 );
 scene.add(mountain);
}

// Driving controls
let acceleration=0;
let steering=0;
let speed=0;
let carX=0;
let distance=0;

function hold(id,callback){
 const btn=document.getElementById(id);
 btn.addEventListener('pointerdown',e=>{
  e.preventDefault();
  callback(true);
 });
 const stop=()=>callback(false);
 btn.addEventListener('pointerup',stop);
 btn.addEventListener('pointercancel',stop);
 btn.addEventListener('pointerleave',stop);
}

hold('accelerate',v=>acceleration=v?1:0);
hold('brake',v=>acceleration=v?-1:0);
hold('left',v=>steering=v?-1:steering===-1?0:steering);
hold('right',v=>steering=v?1:steering===1?0:steering);

// Keyboard
const keys={};
addEventListener('keydown',e=>keys[e.key.toLowerCase()]=true);
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);

// Start position
car.position.set(0,0,0);
camera.position.set(0,5,10);

const clock=new THREE.Clock();

function animate(){
 requestAnimationFrame(animate);
 const dt=Math.min(clock.getDelta(),0.04);

 if(keys['arrowup']||keys['w'])acceleration=1;
 else if(keys['arrowdown']||keys['s'])acceleration=-1;
 else if(!document.querySelector(':active'))acceleration=0;

 const steer=steering||
  ((keys['arrowleft']||keys['a'])?-1:
   (keys['arrowright']||keys['d'])?1:0);

 speed+=acceleration*24*dt;
 speed*=acceleration===0?0.985:0.999;
 speed=Math.max(0,Math.min(65,speed));

 carX+=steer*speed*0.012*dt*30;
 carX=Math.max(-5.5,Math.min(5.5,carX));

 car.position.x=carX;
 car.position.z-=speed*dt*0.12;
 car.rotation.y=steer*-0.12;
 car.rotation.z=steer*-0.035;

 wheels.forEach(w=>w.rotation.x-=speed*dt*0.12);

 // Keep the road and scenery moving around the car
 const worldZ=car.position.z;
 ground.position.z=worldZ;
 road.position.z=worldZ;

 // Repeat road markings
 scene.traverse(obj=>{
  if(obj.userData.dash){
   if(obj.position.z>worldZ+15)obj.position.z-=1000;
  }
 });

 camera.position.x+=(carX*0.65-camera.position.x)*0.06;
 camera.position.y+=(5.5-camera.position.y)*0.05;
 camera.position.z+=(car.position.z+10-camera.position.z)*0.08;
 camera.lookAt(car.position.x,1,car.position.z-7);

 document.getElementById('speed').textContent=
  Math.round(speed*3.6);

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
