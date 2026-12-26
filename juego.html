<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Crazy Rider 0.2</title>
<style>
body {
  margin:0;
  overflow:hidden;
  font:16px Arial;
  background:#222;
  touch-action:none;
}
canvas {display:block}
#hud {
  position:absolute;
  top:12px;
  left:12px;
  background:#172027dd;
  color:white;
  padding:15px;
  border-radius:8px;
}
#controls {
  position:absolute;
  bottom:20px;
  left:15px;
  right:15px;
  display:flex;
  justify-content:space-between;
}
button {
  padding:18px;
  background:#20252bdd;
  color:white;
  border:1px solid #aaa;
  border-radius:12px;
  font-size:20px;
  touch-action:none;
}
</style>
</head>
<body>

<div id="hud">
  <b>CRAZY RIDER 0.2</b><br>
  <span id="stats">Cargando...</span><br>
  <small>WASD / Flechas / Espacio</small>
</div>

<div id="controls">
  <div>
    <button data-k="a">◀️</button>
    <button data-k="d">▶️</button>
  </div>
  <div>
    <button data-k="s">▼</button>
    <button data-k="w">▲</button>
    <button data-k=" ">Salto</button>
  </div>
</div>

<script type="module">

import * as T from
'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

// ESCENA PRINCIPAL

const scene=new T.Scene();

scene.background=new T.Color(0xa8b9c7);
scene.fog=new T.FogExp2(0xa8b9c7,.008);

const camera=new T.PerspectiveCamera(
  65,innerWidth/innerHeight,.1,300
);

const r=new T.WebGLRenderer({
  antialias:true
});

r.setSize(innerWidth,innerHeight);
r.setPixelRatio(Math.min(devicePixelRatio,1.5));
r.shadowMap.enabled=true;
r.shadowMap.type=T.PCFSoftShadowMap;

document.body.append(r.domElement);

// ILUMINACIÓN Y SOMBRAS

scene.add(new T.HemisphereLight(
  0xdcecff,0x77715f,2
));

const sun=new T.DirectionalLight(0xffe1b5,3);

sun.position.set(-25,45,15);
sun.castShadow=true;
sun.shadow.mapSize.set(1024,1024);

Object.assign(sun.shadow.camera,{
  left:-55,
  right:55,
  top:55,
  bottom:-55,
  far:130
});

scene.add(sun);

// TEXTURAS

function tex(base){
  const c=document.createElement('canvas');
  c.width=c.height=256;

  const g=c.getContext('2d');

  g.fillStyle=base;
  g.fillRect(0,0,256,256);

  for(let i=0;i<18000;i++){
    g.fillStyle=Math.random()<.5
      ?'#ffffff12':'#00000018';

    g.fillRect(
      Math.random()*256,
      Math.random()*256,2,2
    );
  }

  const t=new T.CanvasTexture(c);
  t.colorSpace=T.SRGBColorSpace;
  t.wrapS=t.wrapT=T.RepeatWrapping;

  return t;
}

const asphalt=tex('#494b4d');
asphalt.repeat.set(30,30);

const concrete=tex('#a5a29b');
const brick=tex('#967b68');

// CONSTRUCCIÓN DE OBJETOS

function mesh(
  geo,col,x,y,z,p=scene,map=null
){
  const m=new T.Mesh(
    geo,
    new T.MeshStandardMaterial({
      color:col,map
    })
  );

  m.position.set(x,y,z);
  m.castShadow=true;
  m.receiveShadow=true;

  p.add(m);

  return m;
}

function box(
  w,h,d,col,x,y,z,p=scene,map=null
){
  return mesh(
    new T.BoxGeometry(w,h,d),
    col,x,y,z,p,map
  );
}

// CALLES Y ASFALTO

box(
  150,.2,150,
  0xffffff,0,-.1,0,
  scene,asphalt
);

const obstacles=[];

// EDIFICIOS Y ACERAS

for(let side of [-1,1]){

  box(
    5,.24,130,
    0xffffff,side*9,.12,0,
    scene,concrete
  );

  for(let z=-54;z<=54;z+=18){

    const h=10+((z+54)%5)*2;
    const x=side*18;

    box(
      13,h,15,
      0xffffff,x,h/2,z,
      scene,brick
    );

    obstacles.push([x,z,6.8,7.8]);

    box(
      13.5,.4,15.5,
      0x666361,x,h,z
    );

    // Ventanas y fachadas

    for(let y=3;y<h-1;y+=3){

      for(let k=-5;k<=5;k+=3.3){

        box(
          .12,1.8,1.7,
          0x333f49,
          x-side*6.56,y,z+k
        );

        box(
          .16,.08,1.9,
          0xb9b5aa,
          x-side*6.62,y-.95,z+k
        );
      }
    }

    // Entradas y tiendas

    box(
      .15,2.6,3.2,
      0x26343b,
      x-side*6.57,1.3,z
    );

    box(
      .8,.18,5,
      0x354b52,
      x-side*6.8,2.8,z
    );
  }

  // Postes de alumbrado

  for(let z=-55;z<60;z+=14){

    mesh(
      new T.CylinderGeometry(.09,.13,5,8),
      0x555b60,
      side*7.5,2.5,z
    );

    box(
      1.2,.18,.45,
      0xd6d4bf,
      side*7,5,z
    );
  }
}

// SEÑALIZACIÓN VIAL

for(let z=-65;z<65;z+=7){

  box(
    .13,.015,3,
    0xe4c45d,
    0,.015,z
  );
}

// Paso peatonal

for(let x=-6;x<7;x+=1.2){

  box(
    .65,.02,3,
    0xe2e0d8,
    x,.02,30
  );
}

// JUGADOR

const rider=new T.Group();

scene.add(rider);

rider.position.set(3,0,20);

// CONSTRUCCIÓN DE LA BICICLETA

function tube(a,b,rad,col,p=rider){

  const A=new T.Vector3(...a);
  const B=new T.Vector3(...b);
  const v=B.clone().sub(A);

  const m=mesh(
    new T.CylinderGeometry(
      rad,rad,v.length(),10
    ),
    col,0,0,0,p
  );

  m.position.copy(
    A.add(B).multiplyScalar(.5)
  );

  m.quaternion.setFromUnitVectors(
    new T.Vector3(0,1,0),
    v.normalize()
  );

  return m;
}

// RUEDAS

const wheels=[];

for(let z of [-.85,.85]){

  const w=mesh(
    new T.TorusGeometry(.43,.065,10,32),
    0x17191a,
    0,.48,z,rider
  );

  w.rotation.y=Math.PI/2;

  wheels.push(w);

  for(let a=0;a<Math.PI;a+=Math.PI/6){

    const s=box(
      .015,.8,.015,
      0xb6b9bb,
      0,0,0,w
    );

    s.rotation.z=a;
  }
}

// ESTRUCTURA DE LA BICICLETA

for(const [a,b] of [

  [[0,.48,.85],[0,.7,0]],

  [[0,.7,0],[0,1.16,.3]],

  [[0,1.16,.3],[0,.48,.85]],

  [[0,1.16,.3],[0,1.2,-.6]],

  [[0,1.2,-.6],[0,.7,0]],

  [[0,1.4,-.6],[0,.48,-.85]]

]){

  tube(a,b,.045,0x9c2520);
}

// Manubrio y asiento

box(
  .65,.055,.06,
  0x252525,
  0,1.4,-.6,rider
);

box(
  .25,.09,.36,
  0x202020,
  0,1.22,.3,rider
);

// PERSONAJE

const torso=mesh(
  new T.CapsuleGeometry(.23,.38,5,10),
  0x374e65,
  0,1.65,.08,rider
);

torso.rotation.x=-.35;

// Cabeza

mesh(
  new T.SphereGeometry(.19,16,12),
  0xbc896a,
  0,2.06,-.08,rider
);

// Casco

mesh(
  new T.SphereGeometry(
    .21,16,8,
    0,Math.PI*2,
    0,Math.PI/2
  ),
  0x292e32,
  0,2.09,-.08,rider
);

// Brazos y piernas

for(let s of [-1,1]){

  tube(
    [s*.18,1.82,.02],
    [s*.3,1.4,-.6],
    .065,0xbc896a
  );

  tube(
    [s*.12,1.38,.3],
    [s*.23,.95,-.1],
    .095,0x333840
  );

  tube(
    [s*.23,.95,-.1],
    [s*.18,.65,.1],
    .075,0x333840
  );
}

// CONTROLES DE COMPUTADORA

const keys={};

const aliases={
  ArrowUp:'w',
  ArrowDown:'s',
  ArrowLeft:'a',
  ArrowRight:'d'
};

onkeydown=e=>{
  keys[aliases[e.key]||e.key.toLowerCase()]=true;
  e.preventDefault();
};

onkeyup=e=>{
  keys[aliases[e.key]||e.key.toLowerCase()]=false;
};

onblur=()=>{
  Object.keys(keys).forEach(k=>keys[k]=false);
};

// CONTROLES PARA CELULAR

document.querySelectorAll('button').forEach(b=>{

  b.onpointerdown=e=>{
    b.setPointerCapture(e.pointerId);
    keys[b.dataset.k]=true;
  };

  b.onpointerup=
  b.onpointercancel=
  b.onlostpointercapture=()=>{
    keys[b.dataset.k]=false;
  };

});

// VARIABLES DEL JUEGO

let speed=0;
let yaw=0;
let vy=0;
let points=0;
let held=false;

const clock=new T.Clock();

camera.position.set(3,3,26);

// MOTOR DEL JUEGO

function frame(){

  requestAnimationFrame(frame);

  const dt=Math.min(clock.getDelta(),.04);

  // Aceleración y frenado

  speed=Math.max(
    0,
    Math.min(
      13,
      speed+(
        (keys.w?8:0)-
        (keys.s?15:0)-
        speed*.55
      )*dt
    )
  );

  // Dirección

  yaw+=(
    (keys.a?1:0)-
    (keys.d?1:0)
  )*1.8*dt;

  const old=rider.position.clone();

  rider.position.x-=
    Math.sin(yaw)*speed*dt;

  rider.position.z-=
    Math.cos(yaw)*speed*dt;

  // Colisiones con edificios

  for(const [x,z,w,d] of obstacles){

    if(
      Math.abs(rider.position.x-x)<w &&
      Math.abs(rider.position.z-z)<d
    ){

      rider.position.copy(old);
      speed=0;

      break;
    }
  }

  // Límites de la ciudad

  rider.position.x=T.MathUtils.clamp(
    rider.position.x,-70,70
  );

  rider.position.z=T.MathUtils.clamp(
    rider.position.z,-70,70
  );

  // Saltos

  if(
    keys[' '] &&
    !held &&
    rider.position.y===0
  ){
    vy=5;
  }

  held=!!keys[' '];

  if(vy||rider.position.y>0){

    vy-=12*dt;

    rider.position.y+=vy*dt;

    if(rider.position.y<0){

      rider.position.y=0;
      vy=0;
      points+=100;
    }
  }

  rider.rotation.y=yaw;

  // Movimiento de ruedas

  wheels.forEach(
    w=>w.rotateZ(speed*dt/.43)
  );

  // CÁMARA EN TERCERA PERSONA

  camera.position.lerp(

    new T.Vector3(

      rider.position.x+
      Math.sin(yaw)*5,

      rider.position.y+2.8,

      rider.position.z+
      Math.cos(yaw)*5

    ),

    1-Math.exp(-6*dt)
  );

  camera.lookAt(

    rider.position.x-
    Math.sin(yaw)*2,

    rider.position.y+1.3,

    rider.position.z-
    Math.cos(yaw)*2
  );

  // VELOCIDAD Y PUNTUACIÓN

  document.querySelector('#stats').textContent=

    Math.round(speed*3.6)+
    ' km/h | '+
    points+
    ' puntos';

  r.render(scene,camera);
}

frame();

// AJUSTE DE PANTALLA

onresize=()=>{

  camera.aspect=innerWidth/innerHeight;

  camera.updateProjectionMatrix();

  r.setSize(innerWidth,innerHeight);
};

</script>
</body>
</html>
