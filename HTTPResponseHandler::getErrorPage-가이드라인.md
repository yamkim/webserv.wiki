NOTE - 설정해야 되는 부분: _errorPage, _errorPageList
server block에 error_page 세팅이 있는 경우
-- 있음: error_page 찾아서 에러 파일이 존재하는지 찾기
        -- 존재: error_page로 사용
        -- 존재안함: error_page는 ""
-- 없음: error_page는 ""
location block에 error_page 세팅이 있는 경우
-- 있음: error_page 찾아서 에러 파일이 존재하는지 찾기
        -- 존재: error_page로 사용
        -- 존재안함: error_page는 ""
-- 없음: serverBlock의  error_page가 있나?
        -- 있음: server error_page 사용, _errorPageList는 server꺼로 사용
        -- 없음: error_page는 "", _errorPageList도 ""