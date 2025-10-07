<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Heart 3D Particles</title>
<style>
  html,body{
    margin:0;
    height:100%;
    background:#000;
    overflow:hidden;
  }
  #container{width:100%;height:100%;}
  .note{
    position:absolute;
    left:12px;
    bottom:12px;
    color:#777;
    font-size:12px;
  }
</style>
</head>
<body>
<div id="container"></div>
<div class="note">Heart 3D Particles — Three.js</div>

<script src="https://unpkg.com/three@0.156.0/build/three.min.js"></script>
<script>
const container=document.getElementById('container');
const scene=new THREE.Scene();

const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth,window.innerHeight);
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setClearColor(0x000000,1);
container.appendChild(renderer.domElement);

const camera=new THREE.PerspectiveCamera(40,window.innerWidth/window.innerHeight,0.1,1000);
camera.position.set(0,0,3.2);

scene.add(new THREE.AmbientLight(0xffffff,0.6));
const light=new THREE.PointLight(0xffffff,1,10);
light.position.set(2,2,2);
scene.add(light);

// tạo hình tim 3D (thay vì phẳng)
function heartPoint3D(u,v,scale=1){
  // Dựa trên công thức tim 2D mở rộng sang 3D
  const x = 16*Math.pow(Math.sin(u),3);
  const y = 13*Math.cos(u)-5*Math.cos(2*u)-2*Math.cos(3*u)-Math.cos(4*u);
  const z = (Math.random()-0.5)*6; // thêm chiều sâu 3D
  return new THREE.Vector3(x/16*scale, y/16*scale, z/16*scale);
}

function createHeartPoints(count=10000,scale=0.9){
  const pos=new Float32Array(count*3);
  for(let i=0;i<count;i++){
    const u=Math.random()*Math.PI*2;
    const v=Math.random();
    const p=heartPoint3D(u,v,scale);
    // phân bố dày hơn ở trung tâm
    const s=Math.pow(Math.random(),0.8)*0.4;
    p.x+= (Math.random()-0.5)*s;
    p.y+= (Math.random()-0.5)*s;
    p.z+= (Math.random()-0.5)*s;
    pos[i*3]=p.x;
    pos[i*3+1]=p.y;
    pos[i*3+2]=p.z;
  }
  return pos;
}

// hạt tim
const sprite=new THREE.TextureLoader().load('data:image/svg+xml;utf8,\
<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16">\
<circle cx="8" cy="8" r="8" fill="white"/></svg>');

const heartGeom=new THREE.BufferGeometry();
heartGeom.setAttribute('position', new THREE.BufferAttribute(createHeartPoints(12000,0.9),3));
const heartMat=new THREE.PointsMaterial({
  size:0.025,
  map:sprite,
  transparent:true,
  depthWrite:false,
  blending:THREE.AdditiveBlending,
  color:0xff5fa5
});
const heart=new THREE.Points(heartGeom,heartMat);
scene.add(heart);

// sao nền
const starsGeom=new THREE.BufferGeometry();
const starCount=2500;
const starPos=new Float32Array(starCount*3);
for(let i=0;i<starCount;i++){
  const r=12+Math.random()*40;
  const theta=Math.random()*2*Math.PI;
  const phi=Math.random()*Math.PI;
  starPos[i*3]=r*Math.sin(phi)*Math.cos(theta);
  starPos[i*3+1]=r*Math.cos(phi);
  starPos[i*3+2]=r*Math.sin(phi)*Math.sin(theta);
}
starsGeom.setAttribute('position', new THREE.BufferAttribute(starPos,3));
const starsMat=new THREE.PointsMaterial({
  size:0.05,
  color:0xffffff,
  transparent:true,
  opacity:0.9,
  map:sprite,
  depthWrite:false
});
const stars=new THREE.Points(starsGeom,starsMat);
scene.add(stars);

// animation
let t=0;
function animate(){
  requestAnimationFrame(animate);
  t+=0.01;

  heart.rotation.y=t*0.3;
  heart.rotation.x=Math.sin(t*0.2)*0.1;
  stars.rotation.y=t*0.02;

  const pulse=1+Math.sin(t*2)*0.03;
  heart.scale.set(pulse,pulse,pulse);

  renderer.render(scene,camera);
}
animate();

window.addEventListener('resize',()=>{
  camera.aspect=window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth,window.innerHeight);
});
</script>
</body>
</html>
