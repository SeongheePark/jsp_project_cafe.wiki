## 🚩 admin Page
#### ✔️ 관리자 페이지
* 미리 설정한 관리자 비밀번호 일치 시 권한 부여
* 메뉴 관리 기능 (추가, 수정, 삭제)



#### 💻 code

<details markdown="1">
<summary>admin.jsp</summary>

```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<jsp:include page="/layout/header.jsp"></jsp:include>
<style type="text/css">
@import url('https://fonts.googleapis.com/css2?family=Gowun+Dodum&display=swap');
*{
	margin: 0;
	padding: 0;
	box-sizing: border-box;
	font-family: 'Gowun Dodum', sans-serif;
}
.admin-title {
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	margin-top: 20px;
	margin-bottom: 100px;
}

.admin-container {
	display: flex;
	flex-direction: column;
	align-items: center;
	height: 800px;
}
.admin-numCheck {
	margin-left: 80px;
}
.admin-menu {
	padding: 20px;
}
.admin-button {
	margin-left: 100px;
}
input[type=text], [type=password]{
	width : 150px;
	height: 30px;
	background-color: #E7E7E7;
	border: 0;
	border-radius: 20px;
	font-size: 20px;
	text-align: center;
	margin-bottom: 30px;
}
input[type="submit"] {
	margin: 10px;
	border: none;
	background-color: white;
}
input[type="submit"] :hover {
	cursor: pointer;
	
}
</style>
</head>
<body>
	<div class="admin-title">
		<h2>Admin Page</h2>
		<span>관리자 페이지</span>
	</div>
	<div class="admin-container">
		<form action="/project/adminTest" method="post">
	<div class="admin-numCheck">
		<label>관리자 비밀번호 입력 </label><input type="password" name="password" required="required">
	</div>
	<div class="admin-menu">
		<label>menu </label><input type="text" name="menu" required="required">
		<label>price </label><input type="text" name="price" required="required">
	</div>
	<div class="admin-button">
		<input type="submit" value="메뉴추가" name="changeMenu">
		<input type="submit" value="메뉴수정" name="changeMenu">
		<input type="submit" value="메뉴삭제" name="changeMenu">
	</div>
	</form>
	</div>
</body>
</html>
<jsp:include page="/layout/footer.jsp"></jsp:include>
```
</details>

<details markdown="1">
<summary>AdminTest.java</summary>

```java
package com.sh.test;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.sh.dao.MenuDAO;

@WebServlet("/adminTest")
public class AdminTest extends HttpServlet {
	private static final long serialVersionUID = 1L;

	public AdminTest() {

	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		response.setContentType("text/html; charset=UTF-8");
		MenuDAO menuDAO = new MenuDAO();
		String changeMenu = request.getParameter("changeMenu");
		System.out.println(changeMenu);
		String password = request.getParameter("password");
		System.out.println(password);
		String menu = request.getParameter("menu");
		int price = Integer.parseInt(request.getParameter("price"));
		PrintWriter out = response.getWriter();
		if("1004".equals(password)) {
			if ("메뉴추가".equals(changeMenu)) {
				menuDAO.save(menu, price);
				out.print("<script>alert('메뉴 추가하였습니다'); location.href='/project/menuTest' </script>");
			} else if ("메뉴수정".equals(changeMenu)) {
				menuDAO.update(price, menu);
				out.print("<script>alert('메뉴 수정하였습니다'); location.href='/project/menuTest' </script>");
			} else if ("메뉴삭제".equals(changeMenu)) {
				menuDAO.delete(menu);
				out.print("<script>alert('메뉴 삭제하였습니다'); location.href='/project/menuTest' </script>");
			}
		} else {
			out.print("<script>alert('비밀번호가 틀렸습니다!'); location.href='/project/admin.jsp' </script>");
		}
	}

}
```
</details>


#### 📷 View
<details markdown="1">
<summary>image</summary>

![](https://user-images.githubusercontent.com/122020520/229956209-a6514e30-8afa-443e-b2a9-203de4dcf6ce.png)
</details>