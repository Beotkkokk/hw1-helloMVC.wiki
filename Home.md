# Web Framework1

### [hw1-helloMVC - 1771349 HYOJIN KIM]



1. Customer의 정보를 이용해 register form만들기(registerForm.jsp)

   * 회원가입 폼을 일정하게 만들기 위해 table(표)로 전체적인 틀을 생성
   *  태그 안 style로 표 디자인과 글자 정렬
   *  Customer class에 속성값이 있어 그 속성값으로 name지정
   *  submit버튼을 누를 시 action을 get형식으로 doRegister.java로 보냄
     
     
   * Customer.java

   ``` java
   public class Customer {
   
   	private String id;
   	private String password;
   	private String name;
   	private String gender;
   	private String email;
   
   }
   ```

   * registerForm.jsp

   ``` jsp
   <form action="/hw1-helloMVC/doRegister" method="get">
   		
   		<table style="border:3px solid black">
   			<tr align="center"><td colspan="2">Enter Information Here</td></tr>
   			<tr><th>아이디</th><th><input type="text" name="id"></th></tr>
   			<tr><th>비밀번호</th><th><input type="password" name="password"></th></tr>
   			<tr><th>이름</th><th><input type="text" name="name"></th></tr>
   			<tr><th>성별</th><th>남자<input type="radio" name="gender" value="male">
   								여자<input type="radio" name="gender" value="female"></th></tr>
   			<tr><th>이메일</th><th><input type="email" name="email" placeholder="id@host"></th></tr>
   			<tr><th></th><th><input type="submit" value="register"></th></tr>
   		</table>
   		
   	</form>
   ```

   
   
   

2. 회원가입한 정보를 저장하기

   * 회원가입해서 받은 속성들 getParameter()를 이용하여 받아내기

     ``` java
     String id=request.getParameter("id");
     String password=request.getParameter("password");
     String name=request.getParameter("name");
     String gender=request.getParameter("gender");
     String email=request.getParameter("email");
     ```

     

   * CustomerService.java의 Instance를 사용하기 위함

     ``` java
     CustomerService service=(CustomerService) CustomerService.getInstance();
     ```

     

   * 회원가입해서 받은 속성을 저장하고 찾아오기

     ``` java
     service.addCustomer(new Customer(id,password,name,gender,email));
     		
     Customer customer=service.findCustomer(id);
     request.setAttribute("customer", customer);
     ```

     * addCustomer() => CustomerService.java

       ``` java
       public void addCustomer(Customer customer) {
       		customers.put(customer.getId(), customer);
       	}
       ```

     * findCustomer() => CustomerService.java

       ``` java
       public Customer findCustomer(String id) {
       		if(id != null)
       			return(customers.get(id.toLowerCase()));
       		else
       			return null;
       	}
       ```

       

   * 회원가입 완료시 완료 페이지 보여주기

     ``` java
     String page="/view/registerSuccess.jsp";
     ```

     ``` jsp
     <body>
     
     	<h1>You registered successfully</h1>
     	<ul>
     		<li> Id: ${customer.id}</li>
     		<li> Password: ${customer.password}</li>
     		<li> Name: ${customer.name}</li>
     		<li> Gender: ${customer.gender}</li>
     		<li> Email: ${customer.email}</li>
     	</ul>
     
     	<p> <a href="/hw1-helloMVC/index.jsp"> go to home page</a></p>
     	
     </body>
     ```

     ![](E:\Web Frame Programming\hw1\회원가입 성공.PNG)
     
     

3. 로그인 하기

   * 로그인 전달 방식은 POST로 지정

     ``` jsp
     <form action="/hw1-helloMVC/doLogin" method="post">
     ```

     

   * 로그인 한 ID 값과 Password값 가져오기

     ``` java
     String id = request.getParameter("id");
     String password = request.getParameter("password");
     ```

     

   * CustomerService의 Instance값을 가져와서 login메소드 사용

     ``` java
     CustomerService service = (CustomerService)CustomerService.getInstance();
     Customer customer = service.login(id, password);
     ```

     * login() => CustomerService.java
       =>login()안에 findCustomer() 함수를 사용함

       ``` java
       public Customer login(String id, String password) {
       	Customer customer = findCustomer(id);
       	
       	if(customer != null) {
       		if( password.equals(customer.getPassword())  ) {
       			System.out.println("login success");
       			return customer;
       		}
       					
       		else {
       			System.out.println("login failed");
       			return null;
       		}
       	}	
       	return null;
       }
       ```

       

   * 로그인 성공 시 화면, 회원가입시 한 이름을 나타냄

     ``` jsp
     <body>
         
     	<h1> ${customer.name} logged in successfully.</h1>
     	<p>
     		<a href="/hw1-helloMVC/index.jsp"> go to home page </a>
     	</p>
         
     </body>
     ```

     ![](E:\Web Frame Programming\hw1\로그인 성공.PNG)
     
     

   * 로그인 실패 시 화면, 로그인 시 사용한 id 값을 나타냄

     ``` jsp
     <body>
         
     	<h1>Login Failed: ${id} is not present</h1>
     	<p>
     		<a href="/hw1-helloMVC/index.jsp"> go to home page </a>
     	</p>
         
     </body>
     ```

     ![](E:\Web Frame Programming\hw1\로그인 실패.PNG)

