1. github 에서 [New repository]로 새로운 repository 생성

2. 이클립스에서 업로드할 [프로젝트] 에서 우클릭

3. 팝업 메뉴에서 [Team]-[Share Project]

4. [Configure Git Reposotory] 팝업창에서 
   []Use or Create repository in parent folder of project 에 체크하면 화면이 전환된다. 
   선택란의 플젝트 로케이션을 선택하면 바탕색이 반전된다.
   아래쪽의 [Create Repository] 버튼을 클릭
   [Finish] 버튼 클릭 -> 창이 닫힘
	
5. 다시 [프로젝트] 에서 우클릭, [Team]-[Add to index] 클릭

6. 소스코드창 하단의 [Git Staging]탭에서 [Commit Message]를 적고, [Commit] 클릭
    
7. 다시 [프로젝트] 에서 우클릭, [Team]-[Push branch 'master'] 클릭

8. [Push branch master] 팝업창이 열리면,
   github 에서 생성한 repository 화면에서 URI를 복사 (HTTPS 옆의 주소)하여
   [Push branch master] 팝업창의 URI: 에 붙여넣기
   자동 로그인을 위해 github 아이디와 비번 적고, []Store in Secure Store 체크
   [Next] 버튼 클릭 -> [Next] 버튼 클릭 -> [Finish] 버튼 클릭
	
9. Github 에서 [새로고침]하여 소스가 올라왔는지 확인