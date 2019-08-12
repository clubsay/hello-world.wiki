``* * 1. > > 
***
``!DOCTYPE html>

<html lang="ko">
<head><meta charset="utf-8" /><meta http-equiv="X-UA-Compatible" content="IE=edge" /><meta name="viewport" content="width=device-width, initial-scale=1.0" /><meta http-equiv="Content-Type" content="text/html; charset=utf-8" /><link rel="shortcut icon" href="/assets/img/favicon.png" type="image/x-icon" /><title>
	
</title>

    <!--Basic Styles-->
    <link href="/assets/css/bootstrap.min.css?v=1036" rel="stylesheet" /><link href="/assets/css/font-awesome.min.css?v=1036" rel="stylesheet" /><link href="/assets/css/weather-icons.min.css?v=1036" rel="stylesheet" />

    <!--Fonts-->
    <link href="http://fonts.googleapis.com/css?family=Open+Sans:300italic,400italic,600italic,700italic,400,600,700,300" rel="stylesheet" type="text/css" /><link href="http://fonts.googleapis.com/css?family=Roboto:400,300" rel="stylesheet" type="text/css" />
    <!--Beyond styles-->
    <link id="beyond_link" href="/assets/css/beyond.css?v=1036" rel="stylesheet" type="text/css" /><link href="/assets/css/demo.min.css?v=1036" rel="stylesheet" /><link href="/assets/css/typicons.min.css?v=1036" rel="stylesheet" />
    <script src="/assets/js/skins.min.js?v=1036" /></script>
    
    <script>
        var vwindowtype;
        var vstoregroupcode;
        var vstoreuseridx;
        var vstoreboardtype;
        var vstoreboardid;
        var vstoreboardoption;

        function hideandreload() {
            $('#divwindow').hide(100);
            location.reload();
        }

        function reloaddivwindow() {
            $('#divwindow').hide();

            if (vwindowtype == "user") openuserinfo();
            else if (vwindowtype == "board") openboard();
        }

        function hidedivwindow() {
            $('#divwindow').hide(100);
        }
        function showuserinfo(vuseridx, vgroupcode) {
            $('#divwinhtml').html("<div  style='text-align:center;min-height:650px;padding-top:270px;'><img src='/assets/img/loading.gif' /></div>");
            vwindowtype = "user";
            vstoregroupcode = vgroupcode;
            vstoreuseridx = vuseridx;
            openuserinfo();
        }
        function openuserinfo() {
            $('#divwintitle').html("회원 정보");
            $('#divwindow').show(100);

            var option_ = {
                action: '/user/info.aspx',
                method: 'get'
            };
            var data = {
                g:vstoregroupcode,
                uidx: vstoreuseridx
            };
            var form = jQuery.mkForm(option_, data);

            jQuery(form).ajax3(function (ret, type) {
                $('#divwinhtml').html(ret);
            });
            location.href = "#";
        }
        function showboard(vgroupcode, vtype, vbid, voption) {
            $('#divwinhtml').html("<div  style='text-align:center;min-height:650px;padding-top:270px;'><img src='/assets/img/loading.gif' /></div>");
            vwindowtype = "board";
            vstoregroupcode = vgroupcode;
            vstoreboardtype = vtype;
            vstoreboardid = vbid;
            vstoreboardoption = voption;
            openboard();
        }

        function openboard() {
            if (vstoreboardtype == "FB") $('#divwintitle').html("자유 게시판");
            else if (vstoreboardtype == "QB") $('#divwintitle').html("고객센터");
            else if (vstoreboardtype == "NB") $('#divwintitle').html("공지사항");

            $('#divwindow').show(100);

            var vaction = "";

            if (vstoreboardtype == "MESSAGE") vaction = "/board/messageview.aspx";
            else if (vstoreboardtype == "MESSAGEALL") vaction = "/board/messageview.aspx";
            else if (vstoreboardoption == "EDIT") vaction = "/board/edit.aspx";
            else vaction = "/board/view.aspx";

            var option_ = {
                action: vaction,
                method: 'get'
            };
            var data = {
                g: vstoregroupcode,
                btype: vstoreboardtype,
                bid: vstoreboardid
            };
            var form = jQuery.mkForm(option_, data);

            jQuery(form).ajax3(function (ret, type) {
                $('#divwinhtml').html(ret);
            });
            location.href = "#";
        }

        function messagesendview(vgroupcode, vuseridx) {
            $('#divmessagesend').show(100);
            $('#divmessagesend').html("<div  style='text-align:center;min-height:650px;padding-top:270px;'><img src='/assets/img/loading.gif' /></div>");

            vstoreuseridx = vuseridx;

            var option_ = {
                action: '/board/messageform.aspx',
                method: 'get'
            };
            var data = {
                g:vgroupcode,
                uidx: vstoreuseridx
            };
            var form = jQuery.mkForm(option_, data);

            jQuery(form).ajax3(function (ret, type) {
                $('#divmessagesend').html(ret);
            });
            location.href = "#";
        }

        function messagesendhide() {
            $('#divmessagesend').hide(100);
        }
    </script>
    
</head>
<body>
    <!-- Loading Container -->
    <div class="loading-container">
        <div class="loader"></div>
    </div>
    <div id="divmessagesend" tabindex="-1" style="position: absolute; z-index: 9001; width: 100%; height: 100%; display: none;">
    </div>
    <div id="divwindow" tabindex="-1" style="position: absolute; z-index: 9000; width: 100%; height: 100%; display: none;">
        <div style="background-color: rgba(0, 0, 0, 0.5);">
            <div class="widget" style="padding: 50px;">
                <div class="widget-header bordered-bottom bordered-yellow">
                    <span class="widget-caption" style="font-size: 16px;" id="divwintitle">상세 정보</span>
                    <div class="widget-buttons">
                        <button type="button" class="btn btn-info btn-sm" onclick="reloaddivwindow();">새로고침</button>
                        <button type="button" class="btn btn-danger btn-sm" onclick="hidedivwindow();">닫기</button>
                    </div>
                </div>
                <div class="widget-body table-responsive">
                    <div id="divwinhtml" style="min-width: 1740px;">
                        <div style="text-align: center; min-height: 650px; padding-top: 270px;">
                            <img src="/assets/img/loading.gif" />
                        </div>
                    </div>
                </div>
                <div class="widget-header bordered-top bordered-yellow">
                    <div class="widget-buttons">
                        <button type="button" class="btn btn-danger btn-sm" onclick="hidedivwindow();">닫기</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <!--  /Loading Container -->
    <!-- Navbar -->
    <div class="navbar">
        <div class="navbar-inner">
            <div class="navbar-container">
                <!-- Navbar Barnd -->
                <div class="navbar-header pull-left">
                    <a href="#" class="navbar-brand">
                        <small>
                            <img src="/assets/img/logo/logo_default.png" alt="" />
                        </small>
                    </a>
                </div>
                <!-- /Navbar Barnd -->
                <!-- Sidebar Collapse -->
                <div class="sidebar-collapse" id="sidebar-collapse">
                    <i class="collapse-icon fa fa-bars"></i>
                </div>
                <!-- /Sidebar Collapse -->
                <!-- Account Area and Settings --->
                <div class="navbar-header pull-right">
                    <div class="navbar-account">
                        <ul class="account-area">

                            

                            <li>
                                <a class="login-area dropdown-toggle" data-toggle="dropdown">
                                    <div class="avatar" title="View your public profile">
                                        <img src="/assets/img/avatars/admin.png" />
                                    </div>
                                    <section>
                                        <h2><span class="profile"><span> 관리자</span></span></h2>
                                    </section>
                                </a>
                                <!--Login Area Dropdown-->
                                <ul class="pull-right dropdown-menu dropdown-arrow dropdown-login-area">
                                    <!--Theme Selector Area-->
                                    <li class="theme-area">
                                        <ul class="colorpicker" id="skin-changer">
                                            <li><a class="colorpick-btn" href="#" style="background-color: #5DB2FF;" rel="/assets/css/skins/blue.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #2dc3e8;" rel="/assets/css/skins/azure.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #03B3B2;" rel="/assets/css/skins/teal.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #53a93f;" rel="/assets/css/skins/green.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #FF8F32;" rel="/assets/css/skins/orange.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #cc324b;" rel="/assets/css/skins/pink.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #AC193D;" rel="/assets/css/skins/darkred.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #8C0095;" rel="/assets/css/skins/purple.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #0072C6;" rel="/assets/css/skins/darkblue.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #585858;" rel="/assets/css/skins/gray.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #474544;" rel="/assets/css/skins/black.min.css?v=1036"></a></li>
                                            <li><a class="colorpick-btn" href="#" style="background-color: #001940;" rel="/assets/css/skins/deepblue.min.css?v=1036"></a></li>
                                        </ul>
                                    </li>
                                    <!--/Theme Selector Area-->
                                    <li class="dropdown-footer">
                                        <a href="/setting/changepass.aspx">비번변경</a><br />
                                        <a href="/proc/logout.aspx">로그아웃</a>
                                    </li>
                                </ul>
                                <!--/Login Area Dropdown-->
                            </li>
                            <!-- /Account Area -->
                            <!--Note: notice that setting div must start right after account area list.
                        no space must be between these elements-->
                            <!-- Settings -->
                        </ul>
                        <div class="setting">
                            <a id="btn-setting" title="Setting" href="#">
                                <i class="icon glyphicon glyphicon-cog"></i>
                            </a>
                        </div>
                        <div class="setting-container">
                            <label>
                                <input type="checkbox" id="checkbox_fixednavbar">
                                <span class="text">고정 탑바</span>
                            </label>
                            <label>
                                <input type="checkbox" id="checkbox_fixedsidebar">
                                <span class="text">고정 사이드 메뉴</span>
                            </label>
                            <label>
                                <input type="checkbox" id="checkbox_fixedbreadcrumbs">
                                <span class="text">고정 메뉴</span>
                            </label>
                            <label>
                                <input type="checkbox" id="checkbox_fixedheader">
                                <span class="text">고정 헤더</span>
                            </label>
                        </div>
                        <!-- Settings -->
                    </div>
                </div>
                <!-- /Account Area and Settings -->
            </div>
        </div>
    </div>
    <!-- /Navbar -->
    <!-- Main Container -->
    <div class="main-container container-fluid">
        <!-- Page Container -->
        <div class="page-container">
            <!-- Page Sidebar -->
            <div class="page-sidebar" id="sidebar">
                <!-- Page Sidebar Header-->

                <div class="sidebar-header-wrapper">

                    <input type="text" class="searchinput" id="searchuid" onkeyup="entercheck(event);" placeholder="입력후 엔터" />
                    <i class="searchicon fa fa-search"></i>
                    <div class="searchhelper">
                        아이디 or 닉네임 or 이름 검색
                    </div>

                </div>

                <!-- /Page Sidebar Header -->
                <!-- Sidebar Menu -->
                <ul class="nav sidebar-menu">
	<li class="active"><a href="/" title="메인 페이지"><i class="menu-icon glyphicon glyphicon-home"></i><span class="menu-text"> 메인 </span></a></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-desktop"></i><span class="menu-text"> 기본 설정 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/setting/maintenance.aspx" title="사이트 점검유무 페이지"><span class="menu-text">사이트 점검유무</span></a></li><li><a href="/setting/ipmanage.aspx" title="관리자 화이트리스트, 유저 블랙리스트"><span class="menu-text">아이피 관리</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-th"></i><span class="menu-text"> 환경 설정 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/setting/popupmanage.aspx" title="팝업 설정 페이지"><span class="menu-text">팝업 설정</span></a></li><li><a href="/setting/noticemanage.aspx" title="흐르는 공지, 한줄게임 공지"><span class="menu-text">공지사항 설정</span></a></li><li><a href="/setting/bankmanage.aspx" title="계좌 설정 페이지"><span class="menu-text">계좌 설정</span></a></li><li><a href="/setting/bankmessage.aspx" title="계좌쪽지 설정 페이지"><span class="menu-text">계좌쪽지 설정</span></a></li><li><a href="/setting/levelmanage.aspx" title="레벨별 설정 페이지"><span class="menu-text">레벨별 설정</span></a></li><li><a href="/setting/levelsports.aspx" title="레벨별 설정 페이지"><span class="menu-text">레벨별 스포츠 설정</span></a></li><li><a href="/setting/joinmanage.aspx" title="회원가입 설정 페이지"><span class="menu-text">회원가입 설정</span></a></li><li><a href="/setting/evtlogin.aspx" title="출석체크이벤트 설정 페이지"><span class="menu-text">출석체크이벤트 설정</span></a></li>
	</ul></li><li><a href="/user/onlist.aspx" title="접속자 관리"><i class="menu-icon fa fa-user"></i><span class="menu-text"> 접속자 관리 </span></a></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-users"></i><span class="menu-text"> 회원 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/user/list.aspx?state=all" title="전체회원"><span class="menu-text">전체회원</span></a></li><li><a href="/user/list.aspx?state=normal" title="일반회원"><span class="menu-text">일반회원</span></a></li><li><a href="/user/list.aspx?state=check" title="일반회원 중 관심회원"><span class="menu-text">관심회원</span></a></li><li><a href="/user/list.aspx?state=join" title="가입하자마자 회원(로그인 안됨)"><span class="menu-text">승인대기회원</span></a></li><li><a href="/user/list.aspx?state=stop" title="정지회원"><span class="menu-text">정지회원</span></a></li><li><a href="/user/list.aspx?state=test" title="테스트회원(정산에 안잡힘)"><span class="menu-text">테스트회원</span></a></li><li><a href="/user/list.aspx?state=work" title="작업회원(정산에 안잡힘)"><span class="menu-text">작업회원</span></a></li><li><a href="/user/list.aspx?state=rec" title="추천회원"><span class="menu-text">추천회원</span></a></li><li><a href="/user/list.aspx?state=store" title="총판회원"><span class="menu-text">총판회원</span></a></li><li><a href="/user/list.aspx?state=out" title="탈퇴회원"><span class="menu-text">탈퇴회원</span></a></li><li><a href="/user/iplog.aspx" title="접속기록"><span class="menu-text">접속기록</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-sort-amount-desc"></i><span class="menu-text"> *하부 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/store/tree.aspx" title="하부 구조 페이지"><span class="menu-text">하부 구조</span></a></li><li><a href="/store/feetree.aspx" title="하부 지분관리 페이지"><span class="menu-text">하부 지분관리</span></a></li><li><a href="/store/feevirtualtree.aspx" title="하부 가상게임지분관리 페이지"><span class="menu-text">하부 가상게임지분관리</span></a></li><li><a href="/store/ilist.aspx" title="하부 관리 페이지"><span class="menu-text">하부 가입정보</span></a></li><li><a href="/store/list.aspx" title="하부 관리 페이지"><span class="menu-text">하부 목록</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-futbol-o"></i><span class="menu-text"> *게임 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/game/list.aspx" title="게임 리스트"><span class="menu-text">게임 리스트</span></a></li><li><a href="/game/manage.aspx" title="전체 게임 관리 페이지"><span class="menu-text">전체 게임 관리</span></a></li><li><a href="/game/1x2.aspx" title="일반 게임 관리 페이지"><span class="menu-text">일반 게임 관리</span></a></li><li><a href="/game/special.aspx" title="스페셜 게임 관리 페이지"><span class="menu-text">스페셜 게임 관리</span></a></li><li><a href="/game/manual.aspx" title="수동 게임 등록 페이지"><span class="menu-text">수동 게임 관리</span></a></li><li><a href="/game/league.aspx" title="리그별 관리"><span class="menu-text">리그별 관리</span></a></li><li><a href="/game/liveleague.aspx" title="리그별 관리"><span class="menu-text">라이브 리그별 관리</span></a></li><li><a href="/setting/outoddsinfo.aspx" title="배당가져오기 세팅"><span class="menu-text">배당가져오기 세팅</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-gamepad"></i><span class="menu-text"> 가상게임 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/virtual/config/setuse.aspx" title="가상게임 사용여부"><span class="menu-text">가상게임 사용여부</span></a></li><li><a href="/virtual/config/ladder.aspx" title="네임드사다리 세팅 페이지"><span class="menu-text">네임드사다리 세팅</span></a></li><li><a href="/virtual/config/dari.aspx" title="다리다리 세팅 페이지"><span class="menu-text">다리다리 세팅</span></a></li><li><a href="/virtual/config/snail2.aspx" title="달팽이 세팅 페이지"><span class="menu-text">달팽이 세팅</span></a></li><li><a href="/virtual/config/powerball.aspx" title="파워볼 세팅 페이지"><span class="menu-text">파워볼 세팅</span></a></li><li><a href="/virtual/config/kino.aspx" title="스피드키노 세팅 페이지"><span class="menu-text">스피드키노 세팅</span></a></li><li><a href="/virtual/config/lotusoe.aspx" title="로투스홀짝 세팅 페이지"><span class="menu-text">로투스홀짝 세팅</span></a></li><li><a href="/virtual/config/lotusb1.aspx" title="로투스바카라1 세팅 페이지"><span class="menu-text">로투스바카라1 세팅</span></a></li><li><a href="/virtual/config/lotusb2.aspx" title="로투스바카라2 세팅 페이지"><span class="menu-text">로투스바카라2 세팅</span></a></li><li><a href="/virtual/config/lotusdtt.aspx" title="로투스드래곤타이거 세팅 페이지"><span class="menu-text">로투스드래곤타이거 세팅</span></a></li><li><a href="/virtual/config/lotusyth.aspx" title="로투스용호 세팅 페이지"><span class="menu-text">로투스용호 세팅</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-stack-overflow"></i><span class="menu-text"> 베팅 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/betting/onsports.aspx" title="실시간리스트"><span class="menu-text">실시간 스포츠 리스트</span></a></li><li><a href="/betting/onvirtualdari.aspx" title="실시간리스트"><span class="menu-text">실시간 가상게임 리스트</span></a></li><li><a href="/betting/checkvirtualdari.aspx" title="실시간리스트"><span class="menu-text">실시간 가상게임 정보</span></a></li><li><a href="/betting/sports.aspx?rstate=LIVE" title="적중가능성이 남아있는 내역"><span class="menu-text">실베팅 내역</span></a></li><li><a href="/betting/sports.aspx?rstate=ING" title="베팅중 내역 페이지"><span class="menu-text">베팅중 내역</span></a></li><li><a href="/betting/sports.aspx?rstate=ALL" title="전체 내역 페이지"><span class="menu-text">전체 내역</span></a></li><li><a href="/betting/sports.aspx?rstate=WIN" title="적중 내역 페이지"><span class="menu-text">적중 내역</span></a></li><li><a href="/betting/sports.aspx?rstate=LOSE" title="낙첨 내역 페이지"><span class="menu-text">낙첨 내역</span></a></li><li><a href="/betting/sports.aspx?rstate=CAN" title="취소 내역 페이지"><span class="menu-text">취소 내역</span></a></li><li><a href="/betting/virtual.aspx?rstate=ING" title="가상게임 베팅중 내역 페이지"><span class="menu-text">가상게임 베팅중 내역</span></a></li><li><a href="/betting/virtual.aspx?rstate=ALL" title="가상게임 전체 내역 페이지"><span class="menu-text">가상게임 전체 내역</span></a></li><li><a href="/betting/virtual.aspx?rstate=WIN" title="가상게임 적중 내역 페이지"><span class="menu-text">가상게임 적중 내역</span></a></li><li><a href="/betting/virtual.aspx?rstate=LOSE" title="가상게임 낙첨 내역 페이지"><span class="menu-text">가상게임 낙첨 내역</span></a></li><li><a href="/betting/virtual.aspx?rstate=CAN" title="가상게임 취소 내역 페이지"><span class="menu-text">가상게임 취소 내역</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-money"></i><span class="menu-text"> 머니 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/inout/list.aspx?io=ALL" title="충환전 내역 페이지"><span class="menu-text">충환전 내역</span></a></li><li><a href="/inout/list.aspx?io=IN" title="충전 내역 페이지"><span class="menu-text">충전 내역</span></a></li><li><a href="/inout/list.aspx?io=OUT" title="환전 내역 페이지"><span class="menu-text">환전 내역</span></a></li><li><a href="/inout/cashlog.aspx" title="머니 로그 페이지"><span class="menu-text">머니 로그</span></a></li><li><a href="/inout/pointlog.aspx" title="포인트 로그 페이지"><span class="menu-text">포인트 로그</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-file-text-o"></i><span class="menu-text"> 게시판 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/board/notice.aspx" title="공지사항 게시판 페이지"><span class="menu-text">공지사항 게시판</span></a></li><li><a href="/board/noticewrite.aspx" title="공지사항 글쓰기"><span class="menu-text">공지사항 글쓰기</span></a></li><li><a href="/setting/eventlist.aspx" title="이벤트 게시판"><span class="menu-text">이벤트 게시판</span></a></li><li><a href="/setting/eventwrite.aspx" title="이벤트 글쓰기"><span class="menu-text">이벤트 글쓰기</span></a></li><li><a href="/board/free.aspx" title="게시판 페이지"><span class="menu-text">게시판</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-commenting-o"></i><span class="menu-text"> 고객문의 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/board/custom.aspx" title="고객센터 페이지"><span class="menu-text">고객센터</span></a></li><li><a href="/board/sample.aspx" title="고객센터 샘플답변 페이지"><span class="menu-text">고객센터 샘플답변</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-envelope"></i><span class="menu-text"> 쪽지 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/board/message.aspx" title="쪽지 리스트 페이지"><span class="menu-text">쪽지 리스트</span></a></li><li><a href="/board/messageall.aspx" title="전체쪽지 리스트 페이지"><span class="menu-text">전체쪽지 리스트</span></a></li><li><a href="/board/messagesendall.aspx?st=ALL" title="전체쪽지 보내기 페이지"><span class="menu-text">전체쪽지 보내기</span></a></li>
	</ul></li><li><a href="#" class="menu-dropdown"><i class="menu-icon fa fa-pie-chart"></i><span class="menu-text"> 통계 관리 </span><i class="menu-expand"></i></a><ul class="submenu">
		<li><a href="/stats/daily.aspx" title="일별 정산 페이지"><span class="menu-text">일별 정산</span></a></li>
	</ul></li>
</ul>
                
                <!-- /Sidebar Menu -->
            </div>
            <!-- /Page Sidebar -->

            <!-- Page Content -->
            <div class="page-content">
                <!-- Page Breadcrumb -->
                <div class="page-breadcrumbs">
                    <ul class="breadcrumb" >
<li><i class='fa fa-home'></i><a href="/">Home</a></li>
<li class="active"> 메인 </li>
</ul>

                    <span id="date_time" class="pull-right text-danger" style="margin-right: 15px;"></span>
                </div>
                <!-- /Page Breadcrumb -->
                <!-- Page Header -->
                <div class="page-header position-relative">
                    <div class="header-title">
                        <h1>
                            
                        </h1>
                    </div>
                    <!--Header Buttons-->
                    <div class="header-buttons">
                        <a class="sidebar-toggler" href="#">
                            <i class="fa fa-arrows-h"></i>
                        </a>
                        <a class="refresh" id="refresh-toggler" href="javascript:window.location.reload(true)">
                            <i class="glyphicon glyphicon-refresh"></i>
                        </a>
                        <a class="fullscreen" id="fullscreen-toggler" href="#">
                            <i class="glyphicon glyphicon-fullscreen"></i>
                        </a>
                    </div>
                    <!--Header Buttons End-->
                </div>
                <!-- /Page Header -->
                <!-- Page Body -->
                <div class="page-body">
                    <!-- Your Content Goes Here -->
                    
    <div class="row">
        <div class="col-lg-12 col-md-12 col-sm-12 col-xs-12">
            <div class="row">
                <div class="col-lg-2 col-md-2 col-sm-6 col-xs-12">
                    <div class="databox bg-white radius-bordered">
                        <div class="databox-left bg-themesecondary">
                            <div class="databox-piechart">
                                <div data-toggle="easypiechart" class="easyPieChart" d ata-barcolor="#fff" data-linecap="butt" data-percent="0" data-animate="500" data-linewidth="3" data-size="47" data-trackcolor="rgba(255,255,255,0.1)" title="어제 대비 배팅 유저 수 %"><span class="white font-90">0%</span></div>
                            </div>
                        </div>
                        <div class="databox-right ahand" onclick="location.href='/user/list.aspx?state=todaybet'">
                            <span class="databox-number themesecondary">194 명</span>
                            <div class="databox-text darkgray">오늘 배팅유저</div>
                            <div class="databox-stat themesecondary radius-bordered">
                                <i class="stat-icon icon-lg fa fa-users"></i>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-lg-2 col-md-2 col-sm-6 col-xs-12">
                    <div class="databox bg-white radius-bordered">
                        <div class="databox-left bg-themethirdcolor">
                            <div class="databox-piechart">
                                <div data-toggle="easypiechart" class="easyPieChart" data-barcolor="#fff" data-linecap="butt" data-percent="4" data-animate="500" data-linewidth="3" data-size="47" data-trackcolor="rgba(255,255,255,0.2)"><span class="white font-90" title="어제 대비 배팅 금액 %">4%</span></div>
                            </div>
                        </div>
                        <div class="databox-right ahand" onclick="location.href='/betting/sports.aspx?rstate=ALL&sd=2019-08-12'">
                            <span class="databox-number themethirdcolor">89,674,529 원</span>
                            <div class="databox-text darkgray">오늘 배팅금액</div>
                            <div class="databox-stat themethirdcolor radius-bordered">
                                <i class="stat-icon  icon-lg fa fa-money"></i>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-lg-2 col-md-2 col-sm-6 col-xs-12">
                    <div class="databox bg-white radius-bordered">
                        <div class="databox-left bg-themeprimary">
                            <div class="databox-piechart">
                                <div data-toggle="easypiechart" class="easyPieChart" data-barcolor="#fff" data-linecap="butt" data-percent="7" data-animate="500" data-linewidth="3" data-size="47" data-trackcolor="rgba(255,255,255,0.1)" title="어제 대비 충전금액 %"><span class="white font-90">7%</span></div>
                            </div>
                        </div>
                        <div class="databox-right ahand" onclick="location.href='/inout/list.aspx?io=IN&sd=2019-08-12'">
                            <span class="databox-number themeprimary">37,443,000 원</span>
                            <div class="databox-text darkgray">오늘 충전금액</div>
                            <div class="databox-state bg-themeprimary">
                                <i class="fa fa-sign-in"></i>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-lg-2 col-md-2 col-sm-6 col-xs-12">
                    <div class="databox bg-white radius-bordered">
                        <div class="databox-left bg-themefourthcolor">
                            <div class="databox-piechart">
                                <div data-toggle="easypiechart" class="easyPieChart" data-barcolor="#fff" data-linecap="butt" data-percent="9" data-animate="500" data-linewidth="3" data-size="47" data-trackcolor="rgba(255,255,255,0.1)" title="어제 대비 환전금액 %"><span class="white font-90">9%</span></div>
                            </div>
                        </div>
                        <div class="databox-right ahand" onclick="location.href='/inout/list.aspx?io=OUT&sd=2019-08-12'">
                            <span class="databox-number themefourthcolor">41,510,000 원</span>
                            <div class="databox-text darkgray">오늘 환전금액</div>
                            <div class="databox-state bg-themefourthcolor">
                                <i class="fa fa-sign-out"></i>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-lg-2 col-md-2 col-sm-6 col-xs-12">
                    <div class="databox bg-white radius-bordered">
                        <div class="databox-left bg-themefifthcolor">
                            <div class="databox-piechart">
                                <div data-toggle="easypiechart" class="easyPieChart" data-barcolor="#fff" data-linecap="butt" data-percent="0" data-animate="500" data-linewidth="3" data-size="47" data-trackcolor="rgba(255,255,255,0.1)" title="어제 대비 가입유저 %"><span class="white font-90">0%</span></div>
                            </div>
                        </div>
                        <div class="databox-right ahand" onclick="location.href='/user/list.aspx?state=all&sd=2019-08-12'">
                            <span class="databox-number themefifthcolor">0 명</span>
                            <div class="databox-text darkgray">오늘 가입유저</div>
                            <div class="databox-state bg-themefifthcolor">
                                <i class="fa fa-users"></i>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-lg-2 col-md-2 col-sm-6 col-xs-12">
                    <div class="databox bg-white radius-bordered">
                        <div class="databox-left bg-themefifthcolor">
                            <div class="databox-piechart">
                                <div data-toggle="easypiechart" class="easyPieChart" data-barcolor="#fff" data-linecap="butt" data-percent="1" data-animate="500" data-linewidth="3" data-size="47" data-trackcolor="rgba(255,255,255,0.1)" title="어제 대비 접속유저 %"><span class="white font-90">1%</span></div>
                            </div>
                        </div>
                        <div class="databox-right ahand" onclick="location.href='/user/list.aspx?state=all&sd=2019-08-12&copt=T'">
                            <span class="databox-number themefifthcolor">283 명</span>
                            <div class="databox-text darkgray">오늘 접속유저</div>
                            <div class="databox-state bg-themefifthcolor">
                                <i class="fa fa-users"></i>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <div class="row">

        <div class="col-lg-2 col-sm-12 col-xs-12">
            <div class="databox-cell cell-9 text-align-center">
                <div class="databox-row row-6 text-left">
                    <span class="badge badge-blue badge-empty margin-left-5"></span>
                    <span class="databox-inlinetext uppercase darkgray margin-left-5">오늘 충전금 47.42%</span><br />
                    <span class="badge badge-palegreen badge-empty margin-left-5"></span>
                    <span class="databox-inlinetext uppercase darkgray margin-left-5">오늘 환전금 52.58%</span>
                </div>
                <div class="databox-row row-6">
                    <div class="progress bg-palegreen progress-no-radius">
                        <div class="progress-bar progress-bar-blue" role="progressbar" style="width: 47.4244170582498%">
                        </div>
                    </div>
                </div>
            </div>
            <div class="widget">
                <div class="widget-header">
                    <span class="widget-caption">충전-환전 차트</span>

                </div>

                <div class="widget-body">

                    <div class="chartcontainer">
                        <canvas id="bar" height="380" width="250"></canvas>

                    </div>
                </div>
            </div>


        </div>
        <div class="col-lg-2 col-sm-12 col-xs-12">
            <div class="databox-cell cell-9 text-align-center">
                <div class="databox-row row-6 text-left">
                    <span class="badge badge-blue badge-empty margin-left-5"></span>
                    <span class="databox-inlinetext uppercase darkgray margin-left-5">오늘 배팅금 46.63%</span><br />
                    <span class="badge badge-palegreen badge-empty margin-left-5"></span>
                    <span class="databox-inlinetext uppercase darkgray margin-left-5">오늘 배당금 53.37%</span>
                </div>
                <div class="databox-row row-6">
                    <div class="progress bg-palegreen progress-no-radius">
                        <div class="progress-bar progress-bar-blue" role="progressbar" style="width: 46.6253901761048%">
                        </div>
                    </div>
                </div>
            </div>
            <div class="widget">
                <div class="widget-header">
                    <span class="widget-caption">배팅-배당 차트</span>

                </div>

                <div class="widget-body">

                    <div class="chartcontainer">
                        <canvas id="bar2" height="380" width="250"></canvas>

                    </div>
                </div>
            </div>


        </div>
        <div class="col-lg-8 col-sm-12 col-xs-12">
            <div class="row">
                <div class="col-lg-4 col-md-4 col-sm-12 col-xs-12">
                    <div class="databox radius-bordered databox-shadowed databox-vertical">
                        <div class="databox-top bg-orange no-padding">
                            <div class="databox-row">
                                <div class="databox-cell cell-6 text-align-center bg-orange">
                                    <span class="databox-number">27,185,863</span>
                                    <span class="databox-text">총 보유금액</span>
                                </div>
                            </div>
                        </div>
                        <div class="databox-bottom no-padding bg-white">
                            <div class="databox-row">
                                <div class="databox-cell cell-6 text-align-center bordered-right bordered-platinum">
                                    <span class="databox-number lightcarbon" style="font-size: 14px;">27,167,863 원</span>
                                    <span class="databox-text sonic-silver no-margin">회원 보유머니</span>
                                </div>
                                <div class="databox-cell cell-6 text-align-center">
                                    <span class="databox-number lightcarbon" style="font-size: 14px;">18,000 원</span>
                                    <span class="databox-text sonic-silver no-margin">총판 머니</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-lg-4 col-md-4 col-sm-12 col-xs-12">
                    <div class="databox radius-bordered databox-shadowed databox-graded databox-vertical">
                        <div class="databox-top no-padding ">
                            <div class="databox-row">
                                <div class="databox-cell cell-6 text-align-center bg-sky">
                                    <span class="databox-number">1,859,392</span>
                                    <span class="databox-text">회원 보유 포인트 </span>
                                </div>
                                <div class="databox-cell cell-6 text-align-center bg-azure">
                                    <span class="databox-number">0</span>
                                    <span class="databox-text">총판 포인트</span>
                                </div>
                            </div>
                        </div>
                        
                        <div class="databox-bottom no-padding bg-white">
                            <div class="databox-row">
                                <div class="databox-cell cell-6 text-align-center bordered-right bordered-platinum">
                                    <span class="databox-number lightcarbon" style="font-size: 14px;">5,437,880 원</span>
                                    <span class="databox-text sonic-silver no-margin">실배팅 금액</span>
                                </div>
                                <div class="databox-cell cell-6 text-align-center">
                                    <span class="databox-number lightcarbon" style="font-size: 14px;">37,254,619 원</span>
                                    <span class="databox-text sonic-silver no-margin">당첨예상 금액</span>
                                </div>
                            </div>
                        </div>
                        
                    </div>
                </div>
                <div class="col-lg-4 col-md-4 col-sm-12 col-xs-12">
                    <div class="databox radius-bordered databox-shadowed databox-graded databox-vertical">
                        <div class="databox-top no-padding ">
                            <div class="databox-row">
                                <div class="databox-cell cell-6 text-align-center bg-sky">
                                    <span class="databox-number">827</span>
                                    <span class="databox-text">오늘 유저게시글 수 </span>
                                </div>
                                <div class="databox-cell cell-6 text-align-center bg-azure">
                                    <span class="databox-number">828</span>
                                    <span class="databox-text">오늘 유저댓글 수</span>
                                </div>
                            </div>
                        </div>
                        <div class="databox-top no-padding ">
                            <div class="databox-row">
                                <div class="databox-cell cell-6 text-align-center bg-orange">
                                    <span class="databox-number">9</span>
                                    <span class="databox-text">오늘 작업게시글 수 </span>
                                </div>
                                <div class="databox-cell cell-6 text-align-center bg-darkorange">
                                    <span class="databox-number">33</span>
                                    <span class="databox-text">오늘 작업댓글 수</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>


            </div>
            <div class="row">
                <div class="col-lg-12">
                    <div class="widget">
                        <div class="widget-header bordered-bottom bordered-themesecondary">
                            <i class="widget-icon fa fa-tags themesecondary"></i>
                            <span class="widget-caption themesecondary">유저 최근 충환전내역</span>
                        </div>
                        <!--Widget Header-->
                        <div class="widget-body no-padding">
                            <div class="tickets-container">
                                <ul class="tickets-list">
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">pdi9933  (형이야)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-out"></i></span>
                                                <span class="type">환전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">470,000</span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:20:48 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:20:48접수</span>
                                            </div>
                                            <div class="ticket-state bg-danger">
                                                <i class="fa fa-info"></i>
                                            </div>
                                            
                    </div>
                    </li>
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">gerrard022  (오분제라드)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-out"></i></span>
                                                <span class="type">환전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">40,000</span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:17:55 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:17:55접수</span>
                                            </div>
                                            <div class="ticket-state bg-danger">
                                                <i class="fa fa-info"></i>
                                            </div>
                                            
                    </div>
                    </li>
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">iii0009  (뿅간다)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-out"></i></span>
                                                <span class="type">환전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">60,000</span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:10:21 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:14:04 완료</span>
                                        </div>
                                        <div class="ticket-state bg-palegreen">
                                            <i class="fa fa-check"></i>
                                        </div>
                                        
                    </div>
                    </li>
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">mswcom  (상동핫도그)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-out"></i></span>
                                                <span class="type">환전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">2,470,000</span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:10:08 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:14:06 완료</span>
                                        </div>
                                        <div class="ticket-state bg-palegreen">
                                            <i class="fa fa-check"></i>
                                        </div>
                                        
                    </div>
                    </li>
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">kekehk  (쿠쿠히)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-in"></i></span>
                                                <span class="type">충전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">20,000</span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:08:17 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:08:28 완료</span>
                                        </div>
                                        <div class="ticket-state bg-palegreen">
                                            <i class="fa fa-check"></i>
                                        </div>
                                        
                    </div>
                    </li>
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">clfdh77  (히어로정후)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-out"></i></span>
                                                <span class="type">환전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">70,000</span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:07:53 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:14:07 완료</span>
                                        </div>
                                        <div class="ticket-state bg-palegreen">
                                            <i class="fa fa-check"></i>
                                        </div>
                                        
                    </div>
                    </li>
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">wjsalstn99  (chuchu)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-out"></i></span>
                                                <span class="type">환전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">50,000</span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:06:27 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:14:07 완료</span>
                                        </div>
                                        <div class="ticket-state bg-palegreen">
                                            <i class="fa fa-check"></i>
                                        </div>
                                        
                    </div>
                    </li>
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">yyy123  (김빌딩)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-out"></i></span>
                                                <span class="type">환전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">80,000</span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:04:45 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:14:08 완료</span>
                                        </div>
                                        <div class="ticket-state bg-palegreen">
                                            <i class="fa fa-check"></i>
                                        </div>
                                        
                    </div>
                    </li>
                                    
                                    <li class="ticket-item">
                                        <div class="row">
                                            <div class="ticket-user col-lg-4">
                                                <span class="user-name">tkaqhwl  (부커티)</span>
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                            </div>
                                            <div class="ticket-type col-lg-2">
                                                <span class="divider hidden-xs"></span>
                                                
                                                <span class="type"><i class="fa fa-sign-out"></i></span>
                                                <span class="type">환전</span>
                                                <i class="fa fa-krw"></i>
                                                <span class="user-at">800,000</span>
                                                
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">08-12 08:03:41 신청</span>
                                            </div>
                                            <div class="ticket-time col-lg-2 hidden-xs">
                                                <div class="divider hidden-md hidden-sm hidden-xs"></div>
                                                <i class="fa fa-clock-o"></i>
                                                <span class="time">
                                                    08-12 08:06:56 완료</span>
                                        </div>
                                        <div class="ticket-state bg-palegreen">
                                            <i class="fa fa-check"></i>
                                        </div>
                                        
                    </div>
                    </li>
                                    
                                </ul>
                </div>
            </div>
        </div>

    </div>
    </div>
        </div>
    </div>
    <div class="row">
        <div class="col-lg-12 col-md-12 col-sm-12 col-xs-12">
            <div class="well with-header  with-footer">
                <div class="header bg-blue">
                    최근 내역 요약
                </div>
                <div class="flip-scroll">
                    <table class="table table-hover flip-content">
                        
                        <thead class="bordered-darkorange flip-content">
                            <tr>
                                <th>#</th>
                                <th>충전금</th>
                                <th>환전금</th>
                                <th>충전-환전</th>
                                <th>배팅금</th>
                                <th>당첨금</th>
                                <th>배팅-당첨</th>
                                <th>회원가입</th>
                                <th>방문자수</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td class="mainmoney">2019-08-12</td>
                                <td class="mainmoney">37,443,000</td>
                                <td class="mainmoney">41,510,000</td>
                                <td class="mainmoney">-4,067,000</td>
                                <td class="mainmoney">89,674,529</td>
                                <td class="mainmoney">96,164,910</td>
                                <td class="mainmoney">-6,490,381</td>
                                <td class="mainmoney">0</td>
                                <td class="mainmoney">283</td>
                            </tr>
                            <tr>
                                <td class="mainmoney">2019-08-11</td>
                                <td class="mainmoney">109,872,000</td>
                                <td class="mainmoney">87,840,000</td>
                                <td class="mainmoney">22,032,000</td>
                                <td class="mainmoney">320,431,388</td>
                                <td class="mainmoney">277,507,794</td>
                                <td class="mainmoney">42,923,594</td>
                                <td class="mainmoney">2</td>
                                <td class="mainmoney">451</td>
                            </tr>
                            <tr>
                                <td class="mainmoney">2019-08-10</td>
                                <td class="mainmoney">116,321,000</td>
                                <td class="mainmoney">81,880,000</td>
                                <td class="mainmoney">34,441,000</td>
                                <td class="mainmoney">373,324,505</td>
                                <td class="mainmoney">321,122,963</td>
                                <td class="mainmoney">52,201,542</td>
                                <td class="mainmoney">2</td>
                                <td class="mainmoney">467</td>
                            </tr>
                            <tr>
                                <td class="mainmoney">2019-08-09</td>
                                <td class="mainmoney">98,246,000</td>
                                <td class="mainmoney">71,720,000</td>
                                <td class="mainmoney">26,526,000</td>
                                <td class="mainmoney">266,053,605</td>
                                <td class="mainmoney">235,240,273</td>
                                <td class="mainmoney">30,813,332</td>
                                <td class="mainmoney">3</td>
                                <td class="mainmoney">436</td>
                            </tr>
                            <tr>
                                <td class="mainmoney1">이번달</td>
                                <td class="mainmoney1">1,016,447,000</td>
                                <td class="mainmoney1">978,780,000</td>
                                <td class="mainmoney1">37,667,000</td>
                                <td class="mainmoney1">2,715,106,142</td>
                                <td class="mainmoney1">2,566,244,915</td>
                                <td class="mainmoney1">148,861,227</td>
                                <td class="mainmoney1">24</td>
                                <td class="mainmoney1">5,022</td>
                            </tr>
                            <tr>
                                <td class="mainmoney1">저번달</td>
                                <td class="mainmoney1">4,167,000</td>
                                <td class="mainmoney1">4,450,000</td>
                                <td class="mainmoney1">-283,000</td>
                                <td class="mainmoney1">20,416,195</td>
                                <td class="mainmoney1">18,632,605</td>
                                <td class="mainmoney1">1,783,590</td>
                                <td class="mainmoney1">16,370</td>
                                <td class="mainmoney1">263</td>
                            </tr>
                        </tbody>
                        
                    </table>
                </div>
            </div>
        </div>

    </div>
    <div class="row">
        <div class="col-lg-8 col-md-8 col-sm-12 col-xs-12">
            <div class="widget flat radius-bordered">
                <div class="widget-header bg-danger">
                    <span class="widget-caption">관리자 메모</span>
                </div>
                <div class="widget-body">
                    <div id="registration-form">
                        <form role="form">
                            <div class="row">
                                <div class="col-sm-12">
                                    <div class="form-group">
                                        <label for="exampleInputEmail2">메모 내용</label>
                                        <span class="input-icon icon-right">
                                            <textarea name="ctl00$MainContent$memoContents" id="MainContent_memoContents" class="form-control" rows="12"></textarea>
                                            <i class="glyphicon glyphicon-briefcase darkorange"></i>
                                        </span>
                                    </div>

                                </div>

                                <div class="col-sm-6">
                                    <span class="input-icon icon-right">
                                        <input type="password" class="form-control" id="memoPassword" placeholder="메모 비밀번호 입력">
                                        <i class="fa fa-user-secret blue"></i>
                                    </span>
                                </div>
                                <div class="col-sm-6">
                                    <button type="submit" class="btn btn-danger pull-right">저장</button>
                                </div>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </div>
        <div class="col-lg-4 col-md-4 col-sm-12 col-xs-12">
            <div class="widget flat radius-bordered">
                <div class="widget-header bg-success">
                    <span class="widget-caption">방문자-회원가입 차트</span>
                </div>
                <div class="widget-body">
                    <div class="chartcontainer">
                        <font color="#5D3DFF">- 방문자 수</font><br />
                        <font color="#D73D32">- 회원가입 수</font><br />
                        
                        <canvas id="line" height="270" width="300"></canvas>
                        
                    </div>
                </div>
            </div>
        </div>
    </div>





                </div>
                <!-- /Page Body -->
            </div>
            <!-- /Page Content -->
        </div>
        <!-- /Page Container -->
        <!-- Main Container -->

    </div>

    <div id="signarlmessages" style="padding-left: 500px;"></div>



    <!--Basic Scripts-->
    <script src="/assets/js/jquery-2.1.4.min.js?v=1036"></script>
    <script src="/assets/js/ajax.js?v=1036"></script>
    <script src="/assets/js/bootstrap.js?v=1036"></script>
    <script src="/assets/js/slimscroll/jquery.slimscroll.min.js?v=1036"></script>
    <script src="/assets/js/time.js?v=1036"></script>
    <script src="/assets/js/toastr/toastr.js?v=1036"></script>

    <script src="/assets/js/xToto.Query.js?v=1036"></script>

    <!--Beyond Scripts-->
    <script src="/assets/js/beyond.js?v=1036"></script>
    <script src="/assets/js/bootbox/bootbox.js?v=1036"></script>

    <script>
        var vsoundtype = "man1";
        var vsoundmute = false;

        var vRTypeArr = new Array("CH", "EX", "JN", "UQ", "BS", "BL", "SX", "BE", "VL", "VB", "BC", "GR", "ES", "LV");
        
        var vRTypeNameArr = new Array("충전신청", "환전신청", "회원가입", "고객문의", "스포츠 배팅", "가상게임 배팅", "총판환전", "가상보험에러", "관심회원 로그인", "관심회원 배팅", "배팅취소", "스코어 마감처리", "스포츠보험에러", "라이브배팅");
        
        var vRTypeColorArr = new Array("success", "danger", "blue", "info", "maroon", "maroon", "purple", "maroon", "maroon", "maroon", "maroon", "purple", "purple", "palegreen", "palegreen");
        var vRTypeIconArr = new Array("fa-money", "fa-money", "fa-user-plus", "fa-question", "fa-futbol-o", "fa-gamepad", "fa-money", "fa-money", "fa-money", "fa-money", "fa-money", "fa-money", "fa-money", "fa-money");



        function reloadpage() {
            location.reload();
        }

        var vcheckarticleing = false;

        function checkMessage() {
            if (vcheckarticleing == false) {
                vcheckarticleing = true;

                
                $.post("/proc/articlecheck.aspx", function (data) {
                    var varticlearr = data.split("|");

                    for (var i = 0; i < 14; i++) {
                        if (parseInt(varticlearr[i]) > 0) {
                            Notify("<strong>" + vRTypeNameArr[i] + " " + varticlearr[i] + "건</strong>", 'top-right', '3000', vRTypeColorArr[i], vRTypeIconArr[i], true, "/proc/articlecheck.aspx?rtype=" + vRTypeArr[i]);
                        }
                    }

                    vcheckarticleing = false;
                });
                
            }
        }

        $(document).ready(function () {
            setInterval("checkMessage()", 3000); // 3초마다

            setInterval("reloadpage()", 1000 * 60 * 30); /* 30분 후 새로고침 */
        });
    </script>
    <script>
        function entercheck(event) {
            if (event.keyCode == 13) {
                searchID();
                return false;
            }
        }

        function searchID() {
            var search = $("#searchuid").val();
            if (search == "") {
                alert("검색할 아이디를 입력해주세요.");
                return false;
            }
            else {
                location.href = "/user/list.aspx?s_id=" + search;
            }
        }
    </script>

    <!--Page Related Scripts-->
    


    <!--Easy Pie Charts Needed Scripts-->
    <script src="assets/js/charts/easypiechart/jquery.easypiechart.js"></script>
    <script src="assets/js/charts/easypiechart/easypiechart-init.js"></script>
    <!--Flot Charts Needed Scripts-->
    <script src="assets/js/charts/chartjs/Chart.js"></script>


    <script>
        var gridbordercolor = "#eee";

        var InitiateChartJS = function () {
            return {
                init: function () {

                    var barChartData = {
                        labels: ["3일전", "2일전", "1일전", "오늘"],
                        datasets: [
                            {
                                fillColor: themeprimary,
                                strokeColor: themeprimary,
                                data: [98246, 116321, 109872, 37443]
                            },
                            {
                                fillColor: themethirdcolor,
                                strokeColor: themethirdcolor,
                                data: [71720, 81880, 87840, 41510]
                            }
                        ]

                    };

                    var barChartData2 = {
                        labels: ["3일전", "2일전", "1일전", "오늘"],
                        datasets: [
                            {
                                fillColor: themeprimary,
                                strokeColor: themeprimary,
                                data: [266053, 373324, 320431, 89674]
                            },
                            {
                                fillColor: themethirdcolor,
                                strokeColor: themethirdcolor,
                                data: [235240, 321122, 277507, 96164]
                            }
                        ]

                    };

                    var lineChartData = {
                        labels: ["3일전", "2일전", "1일전", "오늘"],
                        datasets: [
                            {
                                fillColor: "rgba(93, 178, 255,.4)",
                                strokeColor: "rgba(93, 178, 255,.7)",
                                pointColor: "rgba(93, 178, 255,.7)",
                                pointStrokeColor: "#fff",
                                data: [436, 467, 451, 283]
                            },
                            {
                                fillColor: "rgba(215, 61, 50,.4)",
                                strokeColor: "rgba(215, 61, 50,.7)",
                                pointColor: "rgba(215, 61, 50,.7)",
                                pointStrokeColor: "#fff",
                                data: [3, 2, 2, 0]
                                
                            }
                        ]

                    };

                    new Chart(document.getElementById("bar").getContext("2d")).Bar(barChartData);
                    new Chart(document.getElementById("bar2").getContext("2d")).Bar(barChartData2);
                    new Chart(document.getElementById("line").getContext("2d")).Line(lineChartData);

                }
            };
        }();
            // If you want to draw your charts with Theme colors you must run initiating charts after that current skin is loaded
            $(window).bind("load", function () {

                InitiateChartJS.init();


                /*Sets Themed Colors Based on Themes*/
                themeprimary = getThemeColorFromCss('themeprimary');
                themesecondary = getThemeColorFromCss('themesecondary');
                themethirdcolor = getThemeColorFromCss('themethirdcolor');
                themefourthcolor = getThemeColorFromCss('themefourthcolor');
                themefifthcolor = getThemeColorFromCss('themefifthcolor');

                //Sets The Hidden Chart Width
                $('#dashboard-bandwidth-chart')
                    .data('width', $('.box-tabbs')
                        .width() - 20);

                //-------------------------Initiates Easy Pie Chart instances in page--------------------//
                InitiateEasyPieChart.init();

                try {
                    //-------------------------Initiates Sparkline Chart instances in page------------------//
                    InitiateSparklineCharts.init();
                } catch (err) { }
            });

    </script>

</body>
</html>
