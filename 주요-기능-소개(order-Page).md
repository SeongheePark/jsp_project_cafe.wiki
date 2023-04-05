## 🚩 order Page
#### ✔️ 주문 내역 페이지
* 주문자 이름을 통해 주문 내역 확인 기능
* 주문 내역 삭제 기능
* 관리자 - 전체 주문 내역 확인 및 삭제 기능 부여



#### 💻 code

<details markdown="1">
<summary>orderTest.java</summary>

```java
package com.sh.test;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.swing.JOptionPane;

import com.sh.dao.MenuDAO;
import com.sh.dao.OrderDAO;
import com.sh.dto.MenuDTO;
import com.sh.dto.OrderDTO;
//import com.tenco.todo.dto.CategoryDTO;

@WebServlet("/orderTest")
public class OrderTest extends HttpServlet {
	private static final long serialVersionUID = 1L;

	public OrderTest() {

	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		response.setContentType("text/html; charset=UTF-8");
		OrderDAO orderDAO = new OrderDAO();
		ArrayList<OrderDTO> orderList = null;
		String action = request.getParameter("action");
		String name = request.getParameter("name");
		String getName = request.getParameter("getName");
		PrintWriter out = response.getWriter();
		if ("edit".equals(action)) {
			if ("관리자".equals(name)) {
				orderList = orderDAO.selectOrder();
			} else {
				orderList = orderDAO.selectOrderByName(getName);
			}
			request.setAttribute("list", orderList);
			RequestDispatcher dispatcher = request.getRequestDispatcher("order_delete.jsp");
			dispatcher.forward(request, response);
		} else if ("delete".equals(action)) {
			String id = request.getParameter("id");
			orderDAO.delete(Integer.parseInt(id));
			out.print("<script>alert('삭제 성공!'); location.href='/project/orderSelectCheck.jsp'</script>");
			out.flush();
		}
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		response.setContentType("text/html; charset=UTF-8");
		OrderDAO orderDAO = new OrderDAO();
		MenuDAO menuDAO = new MenuDAO();
		String name = request.getParameter("name");
		String[] menu = request.getParameterValues("menu");
		String[] count = request.getParameterValues("count");
		ArrayList<MenuDTO> menuList = menuDAO.selectMenu();
		PrintWriter out = response.getWriter();
		if(menu == null) {
			out.print("<script>alert('메뉴를 담아주세요!'); location.href='/project/menuTest'</script>");
			out.flush();				
		} else {
			for (int i = 0; i < menu.length; i++) {
				orderDAO.save(name, menu[i], Integer.parseInt(count[i]));				
				out.print("<script>alert('주문 성공!'); location.href='/project/orderSelectCheck.jsp'</script>");
				out.flush();
			}			
		}
	}

}
```
</details>

<details markdown="1">
<summary>orderSelectCheck.jsp</summary>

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
.order-container {
	display: flex;
	flex-direction: column;
	align-items: center;
	height: 800px;
}
.orderCheck-title {
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	margin-top: 20px;
	margin-bottom: 100px;
}
.order-table {
	display: flex;
	flex-direction: column;
	align-items: center;
	height: 800px;
}
input[type=text] {
	width : 200px;
	height: 40px;
	background-color: #E7E7E7;
	border: 0;
	border-radius: 20px;
	font-size: 20px;
	text-align: center;
	margin-bottom: 30px;
}
input[type=submit] {
	border: none;
	cursor: pointer;
	font-size: 20px;
	background-color: white;
	align-items: center;
}
</style>
</head>
<body>
	<form action="/project/afterOrderTest" method="get">
	<div class="order-container">
	<div class="orderCheck-title">
	<h2>Order</h2>
	<h3>주문 내역 확인</h3>
	</div>
	<p> 이름을 입력하세요 </p> 
	<input type="text" name="name" required="required"> 
	<input type="submit" value="확인">
	</div>
	</form>
</body>
</html>
<jsp:include page="/layout/footer.jsp"></jsp:include>
```
</details>

<details markdown="1">
<summary>order.jsp</summary>

```html
<%@page import="com.sh.dto.OrderDTO"%>
<%@page import="java.util.ArrayList"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<%
	ArrayList<OrderDTO> orderList = (ArrayList<OrderDTO>)request.getAttribute("list");
	String name = (String)request.getAttribute("관리자");
%>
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
.order-container {
	display: flex;
	justify-content: center;
	align-items: center;
}
.order-table {
	display: flex;
	flex-direction: column;
	align-items: center;
	height: 800px;
	margin-left: 100px;
}
h1 {
	margin: 20px;
}
button {
	border: none;
}
th, td {
	text-align: center;
	padding-right: 30px;
	margin-left: 50px;
}
</style>
</head>
<body>
	<div class="order-container">
	<h1>주문 내역 확인</h1> 
	<button type="button" onClick="location.href='orderTest?action=edit&getName=<%=orderList.get(0).getName()%>&name=<%=name%>'">편집</button>
	</div>
	<div class="order-table">
	<table>
		<tr>
			<th>Id</th>
			<th>Name</th>
			<th>Menu</th>
			<th>Count</th>
			<th>Date</th>
		</tr>
		<c:forEach var="orderList" items="${list}">
		<tr>
			<td>${orderList.id}</td>
			<td>${orderList.name}</td>
			<td>${orderList.menu}</td>
			<td>${orderList.count}</td>
			<td>${orderList.date}</td>
			<td><input type="hidden" name="name" value="${orderList.name}"></td>
		</tr>
		</c:forEach>
	</table>
	</div>
</body>
</html>
<jsp:include page="/layout/footer.jsp"></jsp:include>
```
</details>

<details markdown="1">
<summary>order_delete.jsp</summary>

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
.order-container {
	display: flex;
	justify-content: center;
	align-items: center;
}
.order-table {
	display: flex;
	flex-direction: column;
	align-items: center;
	height: 800px;
}
h1 {
	margin: 20px;
}
th, td {
	text-align: center;
	padding-right: 30px;
}
a {
	text-decoration: none;
	color: red;
	font-weight: lighter;
}
button {
	border: none;
}
</style>
</head>
<body>
	<div class="order-container">
	<h1>주문 내역 확인</h1> 
	</div>
	<div class="order-table">
	<table>
		<tr>
			<th>Id</th>
			<th>Name</th>
			<th>Menu</th>
			<th>Count</th>
			<th>Date</th>
		</tr>
		<c:forEach var="orderList" items="${list}">
		<tr>
			<td>${orderList.id}</td>
			<td>${orderList.name}</td>
			<td>${orderList.menu}</td>
			<td>${orderList.count}</td>
			<td>${orderList.date}</td>
			<td><button><a href="orderTest?action=delete&id=${orderList.id}">delete</a></button></td>
		</tr>
		</c:forEach>
	</table>
	</div>
</body>
</html>
<jsp:include page="/layout/footer.jsp"></jsp:include>
```
</details>

#### 📷 View
<details markdown="1">
<summary>image</summary>

![](https://user-images.githubusercontent.com/122020520/229955261-05b1442c-f517-4c5c-8da9-8534eb11df22.png)
</details>
<details markdown="1">
<summary>image</summary>

![](https://user-images.githubusercontent.com/122020520/229955271-0c2f5fba-0ba3-4d4c-9bb8-4ca81010b9ac.png)
</details>
<details markdown="1">
<summary>image</summary>

![](https://user-images.githubusercontent.com/122020520/229955278-46d028bc-01f5-4eb6-9233-ac536cda7715.png)
</details>
