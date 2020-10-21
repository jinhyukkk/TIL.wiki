// 작업 성공여부를 나타내는 플래그

    $success = true;


// 트랙잭션을 시작한다.

    $result = @mysql_query("SET AUTOCOMMIT=0", $conn);
    $result = @mysql_query("BEGIN", $conn);


// 첫번째 작업 수행

    $insertquery  = "INSERT INTO tbl1 (f1, f2) values ('aa', 'bb')";
    $result = @mysql_query($insertquery, $conn);
    if(!$result || @mysql_affected_row($result) == 0) $success = false;


// 두번째 작업 수행

    $insertquery  = "INSERT INTO tbl2 (f1, f2) values ('aa', 'bb')";
    $result = @mysql_query($insertquery, $conn);
    if(!$result || @mysql_affected_row($result) == 0) $success = false;


// 작업 성공/실패 여부에 따라 COMMIT/ROLLBACK 처리한다.

    if(!$success) {
        $result = @mysql_query("ROLLBACK", $conn);
        echo ("롤백되었습니다.");
    } else {
        $result = @mysql_query("COMMIT", $conn);
        echo("입력되었습니다.");
    }



출처: https://leos.tistory.com/entry/PHP-와-MySQL-을-사용시-트랜잭션을-처리하는-방법 [leo's blog]