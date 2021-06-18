//HTML CODE

                    <!-- 생일 입력 추가 -->
                    <div class="profile__list__cont">
                        {? birthday}
                        <!-- 생일 데이터 -->
                        <p class="input-desc birth">{birthday}</p>
                        {:}
                        <!-- 생일 추가 -->
                        <div class="input-new">
                            <select name="yy" id="year"></select>
                            <span class="input-new__txt">년</span>

                            <select name="mm" id="month"></select>
                            <span class="input-new__txt">월</span>

                            <select name="dd" id="day"></select>
                            <span class="input-new__txt">일</span>
                        </div>
                        {/}
                        <p class="input-desc fail" id="devBirthChk" hidden>생년월일을 확인해주세요.</p>
                    </div>

// JS CODE

        $(document).ready(function(){
            var now = new Date();
            var year = now.getFullYear();

            $('#month').append('<option value="">00</option>');
            $('#day').append('<option value="">00</option>');

            // 년도
            for(var i = year ; i >= 1930 ; i--) {
                $('#year').append('<option value="' + i + '">' + i + '</option>');
            }

            // 월별
            for(var i=1; i <= 12; i++) {
                var mm = i > 9 ? i : "0"+i ;
                $('#month').append('<option value="' + mm + '">' + i + '</option>');
            }

            // 일별
            for(var i=1; i <= 31; i++) {
                var dd = i > 9 ? i : "0"+i ;
                $('#day').append('<option value="' + dd + '">' + i+ '</option>');
            }

            $('#year').append('<option value="">0000</option>');
            $("#year > option[value='']").attr("selected", "true");
            $("#year > option[value='']").hide();
            $("#month > option[value='']").hide();
            $("#day > option[value='']").hide();
        });

        // 윤년 계산
        $("#year, #month, #day").change(function () {
            var year = $('#year').val();
            var month = $('#month').val();
            var day = $('#day').val();
            var numberDay = parseInt(day);
            var date = new Date(year, month, 0).getDate();

            for (var i = 1; i <= 31; i++) {
                var dd = i > 9 ? i : "0" + i;
                if (i > date) {
                    $('#day > option[value="' + dd + '"]').hide();
                } else {
                    $('#day > option[value="' + dd + '"]').show();
                }
            }

            if (numberDay > date) {
                $('#day').val(date);
            }

            if ($('#devBirthChk').is(':visible') && year != '' && month != '' && day != '') {
                $("#devBirthChk").hide();
            }
        });