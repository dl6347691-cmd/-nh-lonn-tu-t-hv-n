
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Kho ảnh riêng</title>
<style>
body {
  background:#111;
  color:white;
  font-family:Arial;
  text-align:center;
  padding:20px;
}
h2 {color:#ff70a6}
button {
  background:#ff70a6;
  border:0;
  padding:12px 20px;
  border-radius:12px;
  color:white;
  margin:10px;
}
#gallery {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:12px;
}
.item img {
  width:100%;
  border-radius:12px;
}
.item button {
  padding:8px;
}
</style>
</head>
<body>
<h2>♡ KHO ẢNH CỦA TÔI ♡</h2>
<p>Chọn ảnh để lưu vào kho</p>

<input type="file" id="files" accept="image/*" multiple>
<div id="gallery"></div>

<script>
const gallery = document.getElementById("gallery");
const files = document.getElementById("files");

let db;

const request = indexedDB.open("MyPhotoVault", 1);

request.onupgradeneeded = e => {
  e.target.result.createObjectStore("photos", {
    keyPath:"id",
    autoIncrement:true
  });
};

request.onsuccess = e => {
  db = e.target.result;
  loadPhotos();
};

files.onchange = async () => {
  for (const file of files.files) {
    if (!file.type.startsWith("image/")) continue;
    const tx = db.transaction("photos","readwrite");
    tx.objectStore("photos").add({
      image:file,
      name:file.name
    });
    tx.oncomplete = loadPhotos;
  }
  files.value = "";
};

function loadPhotos() {
  gallery.innerHTML = "";
  const tx = db.transaction("photos","readonly");
  tx.objectStore("photos").openCursor().onsuccess = e => {
    const cursor = e.target.result;
    if (!cursor) return;

    const item = document.createElement("div");
    item.className = "item";

    const img = document.createElement("img");
    const url = URL.createObjectURL(cursor.value.image);
    img.src = url;

    const del = document.createElement("button");
    del.textContent = "Xóa ảnh";
    del.onclick = () => {
      db.transaction("photos","readwrite")
        .objectStore("photos").delete(cursor.value.id)
        .oncomplete = loadPhotos;
    };

    item.append(img,del);
    gallery.appendChild(item);
    cursor.continue();
  };
}
</script>
</body>
</html>
