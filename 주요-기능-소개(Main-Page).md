## 🚩 Main Page
#### ✔️ 메인 화면
* 슬라이드 형식으로 카페 배너 디자인 및 구성 (총 3가지)
* 화면 상단에 이동 가능한 목록 배치 (header)
* 화면 하단에 연락처 포함 (footer)



#### 💻 code

<details markdown="1">
<summary>MainPage.jsp</summary>

```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<head>
<meta charset="UTF-8">
<jsp:include page="/layout/header.jsp"></jsp:include>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js" ></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<style type="text/css">
@import url('https://fonts.googleapis.com/css2?family=Gowun+Dodum&display=swap');
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
	font-family: 'Gowun Dodum', sans-serif;
}
.main-container {
	display: flex;
}
img {
	max-width: 100%;
	width: 800px;
}
h3 {
 font-size: 50px;
 color: #ee2194;
 justify-content: center;
 align-items: center;
 margin: 40px;
}
p {
  justify-content: center;
  align-items: center;
  margin-left: 40px;
  font-size: 30px;
}
</style>
</head>
<body>
<div id="carouselExampleIndicators" class="carousel slide" data-ride="carousel">
  <ol class="carousel-indicators">
    <li data-target="#carouselExampleIndicators" data-slide-to="0" class="active"></li>
    <li data-target="#carouselExampleIndicators" data-slide-to="1"></li>
    <li data-target="#carouselExampleIndicators" data-slide-to="2"></li>
  </ol>
  <div class="carousel-inner">
    <div class="carousel-item active">
      <img src="image/image1.png" class="d-block w-100" alt="...">
    </div>
    <div class="carousel-item">
      <img src="image/image2.png" class="d-block w-100" alt="...">
    </div>
    <div class="carousel-item">
      <img src="image/image3.png" class="d-block w-100" alt="...">
    </div>
  </div>
  <button class="carousel-control-prev" type="button" data-target="#carouselExampleIndicators" data-slide="prev">
    <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="sr-only">Previous</span>
  </button>
  <button class="carousel-control-next" type="button" data-target="#carouselExampleIndicators" data-slide="next">
    <span class="carousel-control-next-icon" aria-hidden="true"></span>
    <span class="sr-only">Next</span>
  </button>
</div>
</body>
<jsp:include page="/layout/footer.jsp"></jsp:include>
```
</details>

<details markdown="1">
<summary>header.jsp</summary>

```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@48,400,0,0" />
<style type="text/css">
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
	font-weight: bolder;
}

.page-container {
	margin: 0;
	padding: 0;
	height: 150px;
	background-color: beige;
	display: flex;
	justify-content: center;
	align-items: center;
}
.header {
	display: flex;
	flex: 1 0 0;
	justify-content: center;
	align-items: center;
}
.header-icon {
	display: flex;
	flex: 0 0 1;
	flex-direction: column;
	align-items: center;
	margin: 10px;
	margin-right: 60px;
	padding: 10px;
	cursor: pointer;
}
</style>
</head>
<body>
	<div class="page-container">
		<div class="header">
			<div class="header-icon" onclick="location.href='/project/mainPage.jsp'">
				<span class="material-symbols-outlined">home</span>
				<span>HOME</span>
			</div>
			<div class="header-icon" onclick="location.href='/project/menuTest'">
				<span class="material-symbols-outlined">menu_book</span>
				<span>MENU</span>
			</div>
				<div class="header-icon" onclick="location.href='/project/shoppingBag.jsp'">
				<span class="material-symbols-outlined">shopping_bag</span>
				<span>SHOPPING BAG</span>
			</div>
			<div class="header-icon" onclick="location.href='/project/orderSelectCheck.jsp'">
				<span class="material-symbols-outlined">local_cafe</span>
				<span>ORDER</span>
			</div>
		</div>
			<div class="header-icon" onclick="location.href='/project/admin.jsp'">
				<span class="material-symbols-outlined">admin_panel_settings</span>
				<span>ADMIN</span>
			</div>
	</div>
</body>
```
</details>

<details markdown="1">
<summary>header.jsp</summary>

```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<link rel="stylesheet"
	href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@48,400,0,0" />
<style type="text/css">
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}
footer {
	display: flex;
	flex: 1 0 0;
	justify-content: center;
	align-items: center;
	background-color: beige;
}
.footer {
	display: flex;
	flex-direction: column;
	align-items: center;
	margin: 10px;
	margin-right: 60px;
	padding: 10px;
}
</style>

	<footer>
		<div class="footer">
			<h2>CONTACT</h2>
			sungheepppp @ gmail.com
		</div>
	</footer>
</body>
</html>
```
</details>

#### 📷 View
<details markdown="1">
<summary>image</summary>

![](https://user-images.githubusercontent.com/122020520/229951929-0c94924f-acd2-4f7a-840e-623d4b6adb0b.png)
</details>