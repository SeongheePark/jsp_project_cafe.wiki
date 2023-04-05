## 🚩 Menu Page
#### ✔️ 메뉴 화면
* 메뉴판 조회 기능
* 메뉴 수량 선택 가능
* 메뉴 선택 후 장바구니 담기 기능



#### 💻 code

<details markdown="1">
<summary>MenuDAO.java</summary>

```java
package com.sh.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import com.sh.dto.MenuDTO;
import com.sh.dto.OrderDTO;
import com.sh.repository.IMenuDAO;
import com.sh.utils.DBHelper;

public class MenuDAO implements IMenuDAO {
	private DBHelper dbHelper;
	private Connection conn;

	public MenuDAO() {
		dbHelper = new DBHelper();
		conn = dbHelper.getConnection();
	}

	public ArrayList<MenuDTO> selectMenu() {
		ArrayList<MenuDTO> list = new ArrayList<>();
		String strQuery = " SELECT menu, price FROM menu ";
		PreparedStatement pStmt = null;
		ResultSet rs = null;
		try {
			pStmt = conn.prepareStatement(strQuery);
			rs = pStmt.executeQuery();
			while (rs.next()) {
				String menu = rs.getString("menu");
				int price = rs.getInt("price");
				MenuDTO dto = new MenuDTO(menu, price);
				list.add(dto);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pStmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return list;
	}

	public int delete(String menu) {
		int resultCount = 0;
		String queryStr = " DELETE FROM menu " + " WHERE menu = ? ";
		PreparedStatement pStmt = null;
		try {
			pStmt = conn.prepareStatement(queryStr);
			pStmt.setString(1, menu);
			pStmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pStmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return resultCount;
	}

	public int update(int price, String menu) {
		int resultCount = 0;
		String quertyStr = " UPDATE menu " + "SET price = ? " + "WHERE menu = ? ";
		PreparedStatement pStmt = null;
		try {
			pStmt = conn.prepareStatement(quertyStr);
			pStmt.setInt(1, price);
			pStmt.setString(2, menu);
			pStmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return resultCount;
	}

	public int save(String menu, int price) {
		int resultCount = 0;
		String quertyStr = " INSERT INTO menu(menu, price) " + "VALUES (?, ?) ";
		PreparedStatement pStmt = null;
		try {
			pStmt = conn.prepareStatement(quertyStr);
			pStmt.setString(1, menu);
			pStmt.setInt(2, price);
			resultCount = pStmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pStmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return resultCount;
	}
}
```
</details>

<details markdown="1">
<summary>menu.jsp</summary>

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
<link href="icheck-bootstrap.css" rel="stylesheet">
<style type="text/css">
@import url('https://fonts.googleapis.com/css2?family=Gowun+Dodum&display=swap');
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
	font-family: 'Gowun Dodum', sans-serif;
}
#menu-container {
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	height: 800px;
	min-height: 100%;
	padding-bottom: 100px;
}
.menu-title {
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	margin-top: 20px;
}
table {
	background-color: #E4BB60;
	margin: 40px;
}
table tr, td{
	padding: 10px;
	margin-right: 5px;
	text-align: center;
}
input[type=number] {
	border: none;
	width: 40px;
	text-align: center;
}
input[type=submit] {
	border: none;
	cursor: pointer;
	font-size: 20px;
	background-color: white;
	align-items: center;
	margin-left: 130px;
}

input[type='checkbox']{
    cursor: pointer;
}

</style>
</head>
<body>
<div id='menu-container'>
	<div class='menu-title'>
	<h2>Menu</h2>
	<span>메뉴</span>
	</div>
	<form action="/project/menuTest" method="post">
	<table>
		<c:set var="count" value="0" />
		<c:forEach var="menuList" items="${list}">
		<tr>
			<td>${menuList.menu}</td>
			<td>${menuList.price}</td>
			<td><input type="number" name="count" min="1"></td>
			<td><input type="checkbox" name="${menuList.menu}" ></td>
		</tr>
		</c:forEach>
	</table>
	<input type="submit" value="장바구니 담기" >
	</form>
</div>
</body>
</html>
<jsp:include page="/layout/footer.jsp"></jsp:include>
```
</details>

<details markdown="1">
<summary>menuTest.java</summary>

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

import com.sh.dao.MenuDAO;
import com.sh.dao.OrderDAO;
import com.sh.dto.MenuDTO;
import com.sh.dto.OrderDTO;

@WebServlet("/menuTest")
public class MenuTest extends HttpServlet {
	private static final long serialVersionUID = 1L;

	public MenuTest() {

	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		MenuDAO menuDAO = new MenuDAO();
		request.setCharacterEncoding("UTF-8");
		response.setContentType("text/html; charset=UTF-8");
		ArrayList<MenuDTO> menuList = null;
		menuList = menuDAO.selectMenu();
		request.setAttribute("list", menuList);
		RequestDispatcher dispatcher = request.getRequestDispatcher("menu.jsp");
		dispatcher.forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		response.setContentType("text/html; charset=UTF-8");

		MenuDAO menuDAO = new MenuDAO();
		ArrayList<MenuDTO> orderListType = menuDAO.selectMenu();
		ArrayList<MenuDTO> getMenu = new ArrayList<MenuDTO>();
		String[] count = request.getParameterValues("count");
		for (int i = 0; i < orderListType.size(); i++) {
			String tempOn = request.getParameter(orderListType.get(i).getMenu());
			if (tempOn != null) {
				int intCount = Integer.parseInt(count[i]);
				MenuDTO dto = new MenuDTO(orderListType.get(i).getMenu(), orderListType.get(i).getPrice(), intCount);
				getMenu.add(dto);
			}
		}
		// list -> ArrayList -> 0: MenuDTO , 1 : MenuDTO ->  MenuDTO.name, id, count
		request.setAttribute("list", getMenu);
		request.setAttribute("count", count);
		RequestDispatcher dispatcher = request.getRequestDispatcher("shoppingBag.jsp");
		dispatcher.forward(request, response);
	}

}
```
</details>

#### 📷 View
<details markdown="1">
<summary>image</summary>

![](https://user-images.githubusercontent.com/122020520/229953191-6d3de3ee-85b0-4ac3-ba96-4d0d7ac0d794.png)
</details>
