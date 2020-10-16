## php 코딩 중에 Null 값을 확인하는 함수의 기준 정리해 봅니다.


    값	               if($var)	isset	empty	is_null
    $var=1	        TRUE	TRUE	FALSE	FALSE
    $var=””;	        FALSE	TRUE	TRUE	FALSE
    $var=”0”;	        FALSE	TRUE	TRUE	FALSE
    $var=0;	        FALSE	TRUE	TRUE	FALSE
    $var=NULL;	        FALSE	FALSE	TRUE	TRUE
    $var	        FALSE	FALSE	TRUE	TRUE
    $var=array()	FALSE	TRUE	TRUE	FALSE
    $var=array(1)	TRUE	TRUE	FALSE	FALSE