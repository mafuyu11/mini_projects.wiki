- 이 내용의 코드는 IE11, Chrome 에서 진행 하였다.
- audio 프로퍼티와 이벤트, sessionStorage 기반으로 진행.

`
<audio autoplay="autoplay" controls="controls" controlslist="nodownload" onended="return play_next(this);">
     <source src="/data/01.mp3" type="audio/mpeg">
 </audio>
<script>
                    onbeforeunload = function() {
                        sessionStorage.setItem('play_time', document.querySelectorAll('audio')[0].currentTime);
                        sessionStorage.setItem('play_src', document.querySelectorAll('audio')[0].children[0].src);
                    }
                    onload = function () {
                        try {
                            document.querySelectorAll('audio')[0].volume = 0.7;
                            if (sessionStorage['play_time'] && sessionStorage['play_src']) {
                                document.querySelectorAll('audio')[0].children[0].src = sessionStorage['play_src'];
                                document.querySelectorAll('audio')[0].load();
                                if (navigator.userAgent.match(/msie|trident|edge/gi)) { // ie 계열에서는 이 이벤트가 동작해야 임의의 타임 지정 가능하다.
                                    document.querySelectorAll('audio')[0].onplaying = function () {
                                        document.querySelectorAll('audio')[0].currentTime = parseFloat(sessionStorage['play_time']);
                                        document.querySelectorAll('audio')[0].play();
                                    }
                                }
                                else {
                                    document.querySelectorAll('audio')[0].currentTime = parseFloat(sessionStorage['play_time']);
                                    document.querySelectorAll('audio')[0].play();
                                }
                            }
                        }
                        catch(ex) { }
                    }
                    function play_next(obj) {
                        if (obj.children[0].src.indexOf('01.mp3') != -1) {
                            obj.children[0].src = '02.mp3';
                        }
                        else if (obj.children[0].src.indexOf('02.mp3') != -1) {
                            obj.children[0].src = '03.mp3';
                        }
                        else {
                            obj.children[0].src = '01.mp3';
                        }
                        sessionStorage.setItem('play_src', obj.children[0].src);
                        obj.load();
                        obj.play();
                    }
                </script>
`
