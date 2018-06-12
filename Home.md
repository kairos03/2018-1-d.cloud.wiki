Welcome to the 2018-1-d.cloud wiki!

# API Spec
## REST API
### list
View : FileList  
Method: GET  
Parameter : path(folder)  
request body : None  
example : localhost/list/hoho/  
explain : 로그인한 유저 <username>/hoho/에 있는 파일 리스트  

### Upload
View : FileList  
Method: POST  
Parameter : path(folder)  
request body : { 'file' : <file> }  
example : localhost/list/hoho/  
explain : 로그인한 유저 <username>/hoho/에 파일 업로드  

### Make Directory
View : FileList  
Method : PUT  
Parameter : path(folder)  
request body : None  
example : localhost/list/hoho/  
explain : 로그인한 유저 <username>/hoho/ 폴더 생성  

### Download
View : FileDetail  
Method: GET  
Parameter : path(file)  
request body : None  
example : localhost/list/hoho/hello.txt  
explain : 로그인한 유저 <username>/hoho/hello.txt 파일 다운로드  

### Delete
View : FileDetail  
Method: DELETE  
Parameter : path(file)  
request body : None  
example : localhost/list/hoho/hello.txt  
explain : 로그인한 유저 <username>/hoho/hello.txt 파일 삭제  

### Move or Copy
View : FileCopyMove  
Method: POST  
Parameter : old_path, new_path  
request body : {'method' : 'cp' or 'mv'}  
example : localhost/list/hoho.txt&hoho/hello.txt  
explain : 로그인한 유저 <username>/hoho.txt 파일을 <username>/hoho/hello.txt로 옮김   

# Agile
## User Story
https://www.slideshare.net/JunyiSong1/scrum-on-user-story