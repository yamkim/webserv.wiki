NOTE:
1. root가 nginx.conf에 있는지 확인  
   -- 있음: 요청받은 파일/폴더명(data._URIFilePath)을 가지고오기   
           (ex. root: /User/yekim/, location: /data)  
   -- 없음: 에러 띄우기 (아직 구현 안됨)  
2. cgi 관련 정보를 맵[key: 사용할 확장자명, value: binary pass 형태로 얻어두기 (참고 1.)  
2. server 블록에서 사용할 index, error_page 받아두기  
3. 요청받은 파일/폴더명을 모든 nginx.conf의 location 경로들과 비교하기   
   (일단 해당하는 req uri가 어떤 location block을 사용할지가 가장 중요!)  
   # 가장 일치하는 로케이션 블록의 설정을 받아오게 될 것임   
4. 매칭되는 location 블록이 설정됨  
   -- 블록 있음: 5. 블록 설정에 따라 진행  
   -- 블록 없음: 추후 고민=============================  
5. error시 반환해줄 page 세팅  
5. request uri의 type을 판단  
   -- 폴더: 끝에 '/'가 붙었는지 확인  
           -- 없음: '/'를 끝에 가지도록 리다이렉션  
           -- 있음: redirection 설정이 되어있는지 확인   
                   -- 됨: 바로 리다이렉션 시키기               
                   -- 안됨: nginx.conf에 server index가 설정되었는지 확인   
                           -- 됨: location index가 설정되었는지 확인   
                                 -- 됨: server index 관련 설정 무시하고 location index로 덮어쓰기  
                                 -- 안됨: server index 사용하기  
                                 서버 컴퓨터에 있는 index 파일인지 확인  
                                 -- 있음: 파싱한 index에 대한 파일이 cgi인지 확인 -- (a)  
                                         -- cgi임: phase = GET_CGI_RUN  
                                         -- cgi아님: phase = GET_FILE  
                                 -- 없음: 403 에러 띄우기 (에러페이지에 대한 설정 같이 넣기)  
                           -- 안됨: autoindex 설정 되었는지 확인  
                                   -- 됨: autoindex 페이지 띄우기  
                                   -- 안됨: 403 에러 띄우기 (에러페이지에 대한 설정 같이 넣기)  
   -- 파일: cgi인지 확인하기 -- (a)  
           -- cgi임: phase = GET_CGI_RUN  
           -- cgi아님: phase = GET_FILE
   -- 없는: 404 에러 띄우기 (에러페이지에 대한 설정 같이 넣기)  
@ error_page: nginx.conf에서 error_page 설정이 있는지 확인  
              -- 있음: 해당 위치의 파일을 가져오기 => phase = GET_FILE  
              -- 없음: 정적 파일 가져오기 => phase = GET_STATIC_HTML  
  (ex. error_page  403 404 405 406 411 497 500 501 502 503 504 505 /error.html;)  
참고 사항  
1. cgi의 경우, 다른 location context에서 정의되어도 index로 사용 가능  
2.   


NOTE: cgi 파트 location 블록과 함께 사용하기  
1. req uri 경로에서 확장자 파싱하기  
2. 확장자가 location path를 순환하며 얻은 경로와 일치하는지 파악하기  
     -- 일치: 7. cgi 작업 전 필요한 변수 세팅하기  
     -- 불일치: phase = GET_FILE  
3. 해당 location 블록 내부에서 바이너리 파일 위치 가져오기  
4. phase = CGI_RUN으로 변경하기  