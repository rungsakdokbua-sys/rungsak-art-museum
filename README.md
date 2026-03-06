<!DOCTYPE html>
<html>

<head>

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Rungsak Dokbua Art Museum</title>

<style>

body{
margin:0;
overflow:hidden;
font-family:Arial;
}

#info{
position:absolute;
top:10px;
left:10px;
background:rgba(0,0,0,0.7);
color:white;
padding:12px;
border-radius:8px;
}

</style>

</head>

<body>

<div id="info">
🎨 Rungsak Dokbua 3D Art Museum<br>
Touch / Drag to look around
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>

<script>

let scene = new THREE.Scene();

let camera = new THREE.PerspectiveCamera(
75,
window.innerWidth/window.innerHeight,
0.1,
1000
);

let renderer = new THREE.WebGLRenderer({antialias:true});

renderer.setSize(window.innerWidth,window.innerHeight);

document.body.appendChild(renderer.domElement);

camera.position.set(0,1.6,5);

const light = new THREE.HemisphereLight(0xffffff,0x444444,1);
scene.add(light);

const floorGeo = new THREE.PlaneGeometry(40,40);
const floorMat = new THREE.MeshStandardMaterial({color:0x999999});
const floor = new THREE.Mesh(floorGeo,floorMat);

floor.rotation.x = -Math.PI/2;
scene.add(floor);

function createWall(x,z,rot){

let geo = new THREE.PlaneGeometry(10,4);
let mat = new THREE.MeshStandardMaterial({color:0xffffff});

let wall = new THREE.Mesh(geo,mat);

wall.position.set(x,2,z);
wall.rotation.y = rot;

scene.add(wall);

}

createWall(0,-10,0);
createWall(0,10,Math.PI);
createWall(-10,0,Math.PI/2);
createWall(10,0,-Math.PI/2);

function createArt(x,z,color){

let geo = new THREE.PlaneGeometry(2,2);
let mat = new THREE.MeshBasicMaterial({color:color});

let art = new THREE.Mesh(geo,mat);

art.position.set(x,2,z);

scene.add(art);

}

createArt(-5,-9,0xff4444);
createArt(0,-9,0x44ff44);
createArt(5,-9,0x4444ff);
createArt(-5,9,0xffff00);
createArt(5,9,0xff00ff);

let keys={};

document.addEventListener("keydown",(e)=>keys[e.key]=true);
document.addEventListener("keyup",(e)=>keys[e.key]=false);

function move(){

let speed=0.1;

if(keys["w"]) camera.position.z-=speed;
if(keys["s"]) camera.position.z+=speed;
if(keys["a"]) camera.position.x-=speed;
if(keys["d"]) camera.position.x+=speed;

}

function animate(){

requestAnimationFrame(animate);

move();

renderer.render(scene,camera);

}

animate();

</script>

</body>
</html>
