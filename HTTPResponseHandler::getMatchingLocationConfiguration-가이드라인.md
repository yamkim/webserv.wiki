NOTE location index 세팅을 위한 GUIDE LINE
1. nginx.conf에 server에 index 세팅이 있는지 확인
   -- 있음: server index가 컴퓨터에 있는지 확인
           -- 있음: serverIndex = data._root + data._URIFilePath + *iter
           -- 없음: serverIndex = ""
   -- 없음: serverIndex = ""
2. nginx.conf에 location에 대한 세팅이 있는지 확인
   -- 있음: location index가 컴퓨터에 있는지 확인
           -- 있음: locationIndex = data._root + data._URIFilePath + *iter
           -- 없음: ""
   -- 없음: locationIndex = serverIndex