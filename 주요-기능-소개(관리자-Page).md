

# 📌 관리자 Page

* 로그인 후 관리자 페이지 접속 시 '심사 요청' 중인 프로젝트 목록 출력 
* 승인된 프로젝트 목록과 반려된 프로젝트 목록 조회 가능
* 프로젝트 제목 클릭시 상세정보를 볼 수 있는 페이지로 이동
* 각 프로젝트마다 승인, 반려 버튼이 있다.

### ✔️ 상태별 프로젝트 목록조회  

### 💻 code

<details>
<summary>ManageController.java</summary>
<div markdown="1">   

```java
GetMapping("/manager.do")
public void managerPage(
		@RequestParam(value="pro_status") String pro_status
		,Model model			
		) {
	log.info("> /tumblbug/managerPage GET..."+pro_status);	
	
	String searchCondition = null ; 
		
	if(pro_status.equals("writing")) {
		searchCondition ="작성 중" ; 
	}else if(pro_status.equals("test")) {
		searchCondition ="심사 중" ; 
	} else if(pro_status.equals("approved")) {
		searchCondition ="승인됨" ; 
	} else if(pro_status.equals("rejected")) {
		searchCondition ="반려됨" ; 
	} else if(pro_status.equals("soon")) {
		searchCondition ="공개예정" ; 
	} else if(pro_status.equals("running")) {
		searchCondition ="진행중" ; 
	} else if(pro_status.equals("closed")) {
		searchCondition ="종료" ; 
	}
		
	model.addAttribute("searchCondition", searchCondition);
	model.addAttribute("cardList", 	this.managerService.getCardList_manager(searchCondition));	
} // managerPage
```

</div>
</details> 

<details>
<summary>ManagerServiceImpl.java</summary>
<div markdown="1">   


```java
@Override
public List<ProjectCard> getCardList_manager(String searchCondition) {
	
    // 1. 로그 
	log.info("> ManagerServiceImpl.getCardList()..."+searchCondition);
	log.info("> ManagerServiceImpl.getCardList()..."+searchCondition);
		
	// 2. 조건에 맞는 프로젝트 얻어오기 
	List<Project> projectList = this.manageMapper.getProjects(searchCondition);
		
	// 3. 카드리스트 얻어오기 
	List<ProjectCard> projectCardList =  new ArrayList<ProjectCard>(); 		
	Iterator<Project> ir = projectList.iterator();
		
		
	while (ir.hasNext()) {
			
		ProjectCard projectCard = new ProjectCard() ; 
		Project project = ir.next(); // 프로젝트 객체 

		projectCard.setProject(project);
		projectCard.setFile(projectMapper.selectByProCd(project.getPro_cd()));
				projectCard.setDetailCategory(projectMapper.getDetailCategory(project.getPro_cd()));
		projectCard.setMember(projectMapper.getMember(project.getM_cd()));
			
		projectCardList.add(projectCard);
	} 
	return projectCardList;
} // getCardList_manager
```

</div>
</details> 

<details>
<summary>ManageMapper.xml</summary>
<div markdown="1">

```xml
<select id="getProjects" resultType="org.doit.ik.domain.Project">
	<![CDATA[
		SELECT *
		FROM project
           WHERE PRO_STATUS = #{searchCondition}
	]]>
</select>
```

</div>
</details> 

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">


<img width="600" alt="관리자page" src="https://github.com/Vida0822/Tumblbug_Spring-Security-Project/assets/132312673/2ccb8e65-c0fe-4619-9891-51049f6db2a2">




</div>
</details> 


<hr>

### ✔️ 프로젝트 심사 
* 각 프로젝트의 승인/반려 여부를 비동기적으로 처리한다. 
* setTimeout() 함수를 사용해 처리되는 동안 '처리 중...' 텍스트를 버튼에 출력한다. 
* 승인, 반려 성공시 각 버튼에 css 효과와 함께 '승인됨', '반려됨'을 출력한다. 

### 💻 code

### 

<details>
<summary>manager.jsp</summary>
<div markdown="1">   

```jsp
<a href="" class="style__ProjectManagementButton-sc-16sdzr6-26 itmomZ">
	승인<input type="hidden" name="pro_cd" value="${projectCard.project.pro_cd}" />	
</a>
<a class="style__ProjectManagementButton-sc-16sdzr6-26 itmomZ remove">
	반려<input type="hidden" name="pro_cd" value="${projectCard.project.pro_cd}" />		
</a>

<script>
// ajax 		
$(".itmomZ").on("click", function(event) {
	event.preventDefault();
														  														
	var button = $(this);
	var buttonText = button.text().trim();
		  
	//	  if(confirm("정말"+buttonText+"하시겠습니까?")){ }
														  
	if (buttonText === "승인") {
		var approved = true;
	} else {
		var approved = false;
	}
		var pro_cd = button.find('input').val();

	$.ajax({
		url: "/tumblbug/examine.do",
		method: "GET",
		data: {
			approved: approved,
			pro_cd: pro_cd
		},
		cache:false,
		success: function(examineResult, status, xhr) {	
    				//alert("성공적으로 처리되었습니다");
					button.text("처리중...")
					if (approved) {
						setTimeout(function() {		
                            // 버튼 요소에 접근하여 배경색 변경
                            button.css("background-color", "green"); 
							button.text("승인됨")
							}, 2000) ; 
					} else {
						setTimeout(function() {
							// 버튼 요소에 접근하여 배경색 변경							     
                            button.css("background-color", "red");                       
							button.text("반려됨")
							}, 2000) ; 
					}
			}, //success 										   
		error: function(xhr, status, error) {
					alert("서버가 불안정하니 잠시 후 다시 시도해주세요");
		} // error
	}); // ajax
});
</script>	
```

</div>
</details> 



<details>
<summary>ManageController.java</summary>
<div markdown="1">   

```java
// 상세보기 승인, 반려 선택시 '프로젝트 상태' 승인됨으로 변경 
@GetMapping("/examine.do")
public ResponseEntity<String> managerPage(
		@RequestParam("pro_cd") String pro_cd, 
		@RequestParam("approved") boolean approved			
) {
	// ajax 처리 필요 
	log.info("> /examine GET - Ajax ...pro_cd="+pro_cd+"approved"+approved);
		
	int examineResult =  this.managerService.examine(pro_cd ,approved);
	log.info("examine 함수 실행후 examineResult"+examineResult) ; 
		
	return examineResult==1 ?  
			new ResponseEntity<>("SUCCESS", HttpStatus.OK) 
			:   new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
} // managerPage
```

</div>
</details> 

<details>
<summary>ManagerServiceImpl.java</summary>
<div markdown="1">   


```java
@Override
public int examine(String pro_cd, boolean approved) {
		
	log.info("> ManagerServiceImpl.examine()...pro_cd"+pro_cd);
	log.info("> ManagerServiceImpl.examine()...approved"+approved);
		
	String searchCondition ; 		
	if(approved) {
		searchCondition = "승인됨"; 
	}else {
		searchCondition = "반려됨"; 
	}		
	return this.manageMapper.examine(pro_cd, searchCondition) ; 		
} // examine
```

</div>
</details> 

<details>
<summary>ManageMapper.xml</summary>
<div markdown="1">

```xml
<update id="examine">
	<![CDATA[
		UPDATE project SET pro_status = #{searchCondition}
		WHERE pro_cd = #{pro_cd}  
	]]>
</update>
```

</div>
</details> 

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="600" alt="심사" src="https://github.com/Vida0822/Tumblbug_Spring-Security-Project/assets/132312673/66b269f7-1467-466a-98e0-6911860beb99">


</div>
</details> 


<hr>

 