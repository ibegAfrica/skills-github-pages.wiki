




<!DOCTYPE html>
<html>
    <head>
       <link rel="shortcut icon" type="myicon" href="quran.png">
        <meta charset="UTF-8">
        <meta http-euiv="viewport" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Qur'an</title>
        <style>
            
            *
            {
                margin: 0;
                padding: 0;
            }
            body{
                min-height: 100vh;
                border: 1px solid white;
                border-radius: 100px;
                background-image: url(quran.png);
            background-size: cover;
            background-repeat: no-repeat;
            background-position: center;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        
            }
            nav
            {
            
                background-color: white;
                box-shadow: 3px 3px 5px rgba(0, 0, 0, 0.1);
            }
            nav ul
            {
                width: 100%;
                list-style: none;
                display: flex;
                justify-content: flex-end;
                align-items: center;
            }
            nav li
            {
        height: 50px;
        
            }
            nav a{
                height: 100%;
                padding: 0 30px;
                text-decoration: none;
                display: flex;
                align-items: center;
                color: black;
            }
            nav a:hover 
            {
                background-color: #f0f0f0;
            }
            nav li:first-child{
                margin-right: auto;
            }
            .sidebar{
                position: fixed;
                top: 0;
                right: 0;
                height: 100vh;
                width: 250px;
                z-index: 999;
        background-color: rgba(211, 79, 252, 0.514);
        backdrop-filter: blur(10px);
        box-shadow: -10px 0 10px rgba(0, 0, 0, 0.1);
        display: none;
        flex-direction: column;
        align-items: flex-end;
        justify-content: flex-start;
            }
            .sidebar li{
                width: 100%;
        
            }
        
            .sidebar a{
                width: 100%;
            }
            .menu-buttom
        {
            display: none;
        }
            @media(max-width: 800px){
              .hideOnMobile {
                display: none;
              } 
            
            .menu-buttom{
                display: block;
            }}
            @media(max-width: 400px){
                .sidebar{
                    width: 100%;
                }
            }
                </style>
                <style>
                    *{
                        margin: 0;
                        padding: 0;
                        box-sizing: border-box;
                    }
                    body{
                        min-width: 100vh;
                       box-sizing: border-box;
                        background-image: url(quran.png);
                        background-repeat: no-repeat;
                        background-size: cover;
                        background-position: center;
                    }
                    h4{
                        color: rgb(214, 27, 27);
                        font-size: 20px;
                        font-family: 'Courier New', Courier, monospace;
                       text-shadow: 8px 7px 10px red;
                    
                
                    }
                    .audio{
                        text-align: center;
                        border: 3px solid white;
                        border-radius: 5%;
                        background-image: url(quran.png);
                        background-position: center;
                        background-repeat: initial;
                        background-size: contain;
                        margin: 1% 5% 2% 5%;
                
                        
                    }
                </style>
    </head>

    <body>
<nav>
    <ul class="sidebar">
        <li onclick=hideSidebar()><a href="#"><svg xmlns="http://www.w3.org/2000/svg" height="26px" viewBox="0 -960 960 960" width="26px" fill="#5f6368"><path d="m256-200-56-56 224-224-224-224 56-56 224 224 224-224 56 56-224 224 224 224-56 56-224-224-224 224Z"/></svg></a></li>
        <li><a href="#">Blog</a></li>
        <li><a href="#">Products</a></li>
        <li><a href="#">About-Us</a></li>
        <li><a href="#">Forum</a></li>
        <li><a href="#">Login</a></li>
    </ul>
    <ul>
        <li style="
        color: white;
        font-size: 25px;
        font-family: fantasy;
        text-shadow:  3px 3px 8px blueviolet;
        color: white;"><a href="#Qu'ran.html">Al'Qur'an</a></li>
        <li class="hideOnMobile"><a href="#">Blog</a></li>
        <li class="hideOnMobile"><a href="#">Products</a></li>
        <li class="hideOnMobile"><a href="#">Abou-Us</a>
        <li class="hideOnMobile"><a href="#">Forum</a></li>
        <li class="hideOnMobile"><a href="#">Login</a></li>
        <li class="menu-buttom" onclick=showSidebar()><a href="#"><svg xmlns="http://www.w3.org/2000/svg" height="26px" viewBox="0 -960 960 960" width="26px" fill="#5f6368"><path d="M120-240v-80h720v80H120Zm0-200v-80h720v80H120Zm0-200v-80h720v80H120Z"/></svg></a></li>
   
</nav>

<body>
    <header style="border: 3px solid white;
    border-radius: 10%;
    margin: 10px; 
    color: white;
    font-size: 25px;
    font-family: 'Courier New', Courier, monospace;
    text-align: center;
    text-shadow: 3px 3px 10px white;

                 background-color: transparent;
                 padding: 10px;
                 margin: 2px 250px 5px 250px;
                 background-color: rgba(17, 8, 8, 0.616);
    ">KARATUN QUR'ANI MAI GIRMA</header>
    <!--audio section-->
    <div class="audio">
    <section><h4>Suratul Fatihatul KItab</h4><br><br><audio controls><source src="001.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul Baqara</h4<br><br><audio controls><source src="002.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul Al'imran</h4<br><br><audio controls><source src="003.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul Nisa'i</h4<br><br><audio controls><source src="004.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul Ma'ida</h4<br><br><audio controls><source src="005.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul An'am</h4<br><br><audio controls><source src="006.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul A'araf</h4<br><br><audio controls><source src="007.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul Anfal</h4<br><br><audio controls><source src="008.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul Tauba</h4<br><br><audio controls><source src="009.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul YUnus</h4<br><br><audio controls><source src="010.mp3" type="audio/mpeg"></audio></section>
    <section><h4>Suratul Hud</h4<br><br><audio controls><source src="011.mp3" type="audio/mpeg"></audio></section>
        <section><h4>Suratul Hud</h4<br><br><audio controls><source src="012.mp3" type="audio/mpeg"></audio></section>
            <section><h4>Suratul Hud</h4<br><br><audio controls><source src="013.mp3" type="audio/mpeg"></audio></section>
                <section><h4>Suratul Hud</h4<br><br><audio controls><source src="014.mp3" type="audio/mpeg"></audio></section>
                    <section><h4>Suratul Hud</h4<br><br><audio controls><source src="015.mp3" type="audio/mpeg"></audio></section>
                        <section><h4>Suratul Hud</h4<br><br><audio controls><source src="016.mp3" type="audio/mpeg"></audio></section>
0                            <section><h4>Suratul Israi</h4<br><br><audio controls><source src="017.mp3" type="audio/mpeg"></audio></section>
                                <section><h4>Suratul Khahfi</h4<br><br><audio controls><source src="018.mp3" type="audio/mpeg"></audio></section>
                                    <section><h4>Suratul Maryam</h4<br><br><audio controls><source src="019.mp3" type="audio/mpeg"></audio></section>
                                        <section><h4>Suratul Daha</h4<br><br><audio controls><source src="020.mp3" type="audio/mpeg"></audio></section>
                                            
</div>

<script>
    function showSidebar(){
        const sidebar = document.querySelector('.sidebar')
        sidebar.style.display = 'flex'
    }
    function hideSidebar(){
           const sidebar = document.querySelector('.sidebar')
        sidebar.style.display = 'none'

    }
   
</script>
    </body>
</html>

