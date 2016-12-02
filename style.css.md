/* http://meyerweb.com/eric/tools/css/reset/ 
   v2.0 | 20110126
   License: none (public domain)
*/

html, body, div, span, applet, object, iframe,
h1, h2, h3, h4, h5, h6, p, blockquote, pre,
a, abbr, acronym, address, big, cite, code,
del, dfn, em, img, ins, kbd, q, s, samp,
small, strike, strong, sub, sup, tt, var,
b, u, i, center,
dl, dt, dd, ol, ul, li,
fieldset, form, label, legend,
table, caption, tbody, tfoot, thead, tr, th, td,
article, aside, canvas, details, embed, 
figure, figcaption, footer, header, hgroup, 
menu, nav, output, ruby, section, summary,
time, mark, audio, video {
	margin: 0;
	padding: 0;
	border: 0;
	font-size: 100%;
	font: inherit;
	vertical-align: baseline;
}
/* HTML5 display-role reset for older browsers */
article, aside, details, figcaption, figure, 
footer, header, hgroup, menu, nav, section {
	display: block;
}
body {
	line-height: 1;
}
ol, ul {
	list-style: none;
}
blockquote, q {
	quotes: none;
}
blockquote:before, blockquote:after,
q:before, q:after {
	content: '';
	content: none;
}
table {
	border-collapse: collapse;
	border-spacing: 0;
}

/*---------------------------------------------------------
                        Fonts
----------------------------------------------------------*/
@font-face {
	font-family: nexa;
	src: url("../fonts/nexa_light.otf");
}

@font-face {
	font-family: nexa_bold;
	src: url("../fonts/nexa_bold.otf");
}

/*---------------------------------------------------------
                        Main CSS
----------------------------------------------------------*/
*, *:before, *:after {
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
  box-sizing: border-box;
}

body{
    background-color: white;
    font-family: "Nexa_Light", "Arial", "Helvetica", sans-serif; 
    line-height: 1.5em;
    background-color:  #f3e5d8;
}

h1{ 
    font-family: "Nexa_Bold";
    font-size: 2.375em;
    color: #00d66c
}

h2{
    font-family: "Nexa_Bold";
    font-size: 2.375em;
    color: #00d66c;
    margin-bottom: 1em;
    line-height: 1.5em;
}

a{
    color: black;
    text-decoration: none;
}

a:visited{
    color: black;
}

/*---------------------------------------------------------
                        Header
----------------------------------------------------------*/
header nav{
    box-shadow: 0 .3125em .625em 0 rgba(0,0,0,.15);
    background-color: #fff;
}

header nav ul{
    display:-webkit-box; /*old prefixed for webkit*/
    display:-moz-box; /*old prefixed for mozilla*/
    display:-ms-flexbox; /*inbetween prefixed for ie*/
    display:-webkit-flex; /*new prefixed for webkit*/
    display:flex; /*new*/
    flex-direction: row;
    justify-content: space-between;
    padding: .3em 1.5em;
    font-weight: 600;
}
header li a, header a:visited{
    color: #00d66c;
}

header li a:hover{
    color: #2800a0;
}
header nav li:nth-child(2){
    width: 15em;
    height: 4em;
    background-image: url(../images/transavia_logo.png);
    background-repeat: no-repeat;
    background-size: cover;
    text-indent: -60em;
     
}

@media screen and (max-width: 43.750em) {
    header nav li:nth-child(2){
        background-image: url(../images/t-logo.png);
        width: 6em;
    }
}

@media screen and (max-width: 63.125em) {
    header span{
    display:-webkit-box; /*old prefixed for webkit*/
    display:-moz-box; /*old prefixed for mozilla*/
    display:-ms-flexbox; /*inbetween prefixed for ie*/
    display:-webkit-flex; /*new prefixed for webkit*/
    display:flex; /*new*/
    margin-left: -.4em;
        
    }
}
@media screen and (max-width: 43.750em) {
    header span{
        text-indent: -60em;
        padding-bottom: 0;   
    }
}

header img{
    width: 100%;
}

h1{
    padding: 2em 0;
    text-align: center;
    border-radius: 2rem;
}

/*---------------------------------------------------------
                        Filter & sorteer
----------------------------------------------------------*/
aside{
    float: left;
    width: 20%;
    border: 1px solid #ccc;
    border-radius: 1rem;
    margin: 4.5em 2em 0em;
    background-color: #fff;
}

aside h3{
    background-color: #ff3268;
    border-top-left-radius: .5rem;
    border-top-right-radius: .5rem;
    text-align: center;
    color: #fff;
    padding: 1em;
    margin-bottom: 1em;
}

aside fieldset{
    padding: 0  1.5em;
}

aside legend{
    text-align: left;
}

aside button{
    display: none;
}

aside select{
    width: 100%;
    height: 3em;
    font-family: nexa_bold;
    font-size: 1rem;
}

aside label {
    display: block;
}

aside label span{
    margin: 1em 0 0 -1em;
}

input[type='checkbox'] {
   transform:scale(2, 2);
}

button.back_f{
    color: #202020;
    padding: .4375rem 1.5rem .5625rem;
    border-radius: .5rem;
    background-color: #fff;
    border: .0625em solid #91a3b7;
    box-shadow: inset 0 -.1875em .125rem #91a3b7;
}

button.back_f:active {
    color: #202020;
    background-color: #f5f8fa;
    box-shadow: inset 0 .1875em .0625em #91a3b7;
}

@media screen and (max-width: 1089px) {
    aside{
        float: none;
    }
    
    fieldset, aside h3, main button{
        display:none;
    }
    
    
    aside button{
    visibility: visible;
    font-weight: bold;
    color: #fff;
    background-color: #ff3268;
    box-shadow: inset 0 -.1875em .0625em #ca2b55;
    padding: .4375rem 1.5rem .5625rem;
    border-radius: 1.25rem;
    -webkit-transition: background-color .2s linear;
    transition: background-color .2s linear;
    margin-right: 1em;
}
    

/*
    aside{
        
        float: none;
    }
*/

aside button:hover{
        background-color: #ff658e;
}
  
aside button{
        display: block;
        margin: 0 auto;
        font-size: 1.2rem;
}
}
/*---------------------------------------------------------
                        Verhalen (main)
----------------------------------------------------------*/
main{
    width: 75%;
}

main button{
    width: 20%
}

.verhalen{
    display:-webkit-box; /*old prefixed for webkit*/
    display:-moz-box; /*old prefixed for mozilla*/
    display:-ms-flexbox; /*inbetween prefixed for ie*/
    display:-webkit-flex; /*new prefixed for webkit*/
    display:flex; /*new*/
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: center;
}

.verhalen article{
    margin: 2.5rem .5em 0;
    display: block;
    background-color: #fff;
    border-radius: 1em;
    border: .0625em solid #ccc ;
}

.verhalen h4, .verhalen time{
    padding: 0 1em;
}

.verhalen img{
    width: 21em;
    height: 15em;
    border-radius: 1em;
}

img.likes{
    height: 2em;
    width: 2em;
    border-radius: 0;
    display: block;
    margin: 0  .5em 0 auto;
}

.verhalen nav{
    margin: 2em 0 2em 0;
    width: 100%;
}

.verhalen nav ul{
    display:-webkit-box; /*old prefixed for webkit*/
    display:-moz-box; /*old prefixed for mozilla*/
    display:-ms-flexbox; /*inbetween prefixed for ie*/
    display:-webkit-flex; /*new prefixed for webkit*/
    display:flex; /*new*/
    flex-direction: row;
    justify-content: center;
}

.verhalen nav li{
    padding: .2em;
}

.verhalen a.active{
    color: #2800a0;
    text-decoration: underline;
    font-weight: 900;
    font-size: 1rem;  
}

.verhalen nav span{
    color: gray;
    
}

.verhalen a:hover{
    color: #2800a0;
}

@media screen and (max-width: 1279px){
   main{
    width: 65%;
    }

main button{
    width: 20%
    }
}

@media screen and (max-width: 1080px){
    .verhalen article{
        margin: auto;
    }
}
/*---------------------------------------------------------
                        Aanbevolen
----------------------------------------------------------*/
.aanbevolen{
    display:-webkit-box; /*old prefixed for webkit*/
    display:-moz-box; /*old prefixed for mozilla*/
    display:-ms-flexbox; /*inbetween prefixed for ie*/
    display:-webkit-flex; /*new prefixed for webkit*/
    display:flex; /*new*/
    flex-direction: row;
    justify-content: space-around;
    flex-wrap: wrap;
    background-color: white;
    padding-bottom: 5em;
}

.aanbevolen h2{
    width: 100%;
}
section.aanbevolen article{
    margin-top: 1em;
    background: rgba(255,255,255, 0.701961);
    padding:  0 0 1.25rem ;
    border-radius: 1em;
    border: 1px solid #ccc;
    width: 16em;
}

.aanbevolen h4, .aanbevolen time{ 
    padding-left: 1em;
}

.aanbevolen img{
    width: 16em;
    height: 12em;
    border-radius: .5em;
}

.aanbevolen img.likes{
    height: 2em;
    width: 2em;
    border-radius: 0;
    display: block;
    margin: 0  .5em 0 auto;
}

/*---------------------------------------------------------
                        Verhaal
----------------------------------------------------------*/
.verhaal{
    text-align: center;
}

.verhaal i{    
    width: 100%;   
}
.verhaal button{
    background-color: transparent;
    border: 0;
}
.verhaal button i:hover, .verhaal button i:active{
    color: #00d66c; 
}

.verhaal .langetekst{
    display: flex;
    flex-direction: column;
        
}

.verhaal .langetekst p{
    white-space: pre-wrap;
}
/*---------------------------------------------------------
                        Reactie
----------------------------------------------------------*/
.reactie{
    background-color: #f3e5d8;
}

.reactie h3{
    color: #2800a0;
    text-align: center;
    padding-top:  1em;
}

.reactieFormulier{
    background: rgba(255,255,255, 0.701961);
    border-radius: 1.25em;
    margin: 2em;
    display: flex;
    justify-content: center;
     
}

.reactieFormulier label{
    display: flex;
    margin: 2em;
    background: #fff;
    text-align: center;
}

.reactieFormulier textarea{
    width: 100%;
    border-radius: .5rem;
    border: .0625rem solid #91a3b7;
    box-shadow: 0 .1875rem .0625rem #91a3b7;
    padding: 0;
    display: flex; 
    margin: 1em; 
}

@media screen and (max-width: 670px) {
    .reactieFormulier textarea{
        width: 90%;

        
    }
}

button{
    color: #fff;
    background-color: #ff3268;
    box-shadow: inset 0 -.1875em .0625em #ca2b55;
    padding: .4375em 1.5em .5625em;
    border-radius: 1.25em;
    -webkit-transition: background-color .2s linear;
    transition: background-color .2s linear;
}

button:hover{
        background-color: #ff658e;
}

.reactie article{
    border-bottom: 1px solid rgba(255,255,255, 0.701961);
}

.reactie img{
    width: 5em;
}

/*---------------------------------------------------------
                        Login/Registreer basic
----------------------------------------------------------*/
label{
    padding-left: 1em;
    display: block;
}

form a{
    display: block;
    color: #2800a2;
    font-family: "Nexa Bold";
    padding: .5em;    
}

form a:hover{
    color: #2800a2;
}

header form a::before{
    position: relative;
    content: ">";
    display: inline-block;
    padding-left: 1em;
    width: 0.6em;
    height: 0.4em;
}

input{
    border-radius: .5rem;
    margin: 0 2em 2em 2em;
    border: .0625rem solid #91a3b7;
    box-shadow: 0 .1875rem .0625rem #91a3b7;
    padding: .5rem 1rem .5rem .3rem;
}
/*  disable button   background-color: #e6e6e6!important;
    color: #ccc!important;
    box-shadow: none;
}*/
form button{
    font-weight: bold;
    color: #fff;
    background-color: #ff3268;
    box-shadow: inset 0 -.1875em .0625em #ca2b55;
    padding: .4375em 1.5em .5625em;
    border-radius: 1.25em;
    -webkit-transition: background-color .2s linear;
    transition: background-color .2s linear;
    margin-right: 1em;
    display: block;
    margin-bottom: .5em;
}

form button:hover{
        background-color: #ff658e;
}
form button:active {
    top: .125rem;
}

button.back{
    color: #202020;
    padding: .4375em 1.5em .5625em;
    border-radius: .5rem;
    background-color: #fff;
    border: .0625em solid #91a3b7;
    box-shadow: inset 0 -.1875em .125rem #91a3b7;
    display: block;
}

button.back:active {
    color: #202020;
    background-color: #f5f8fa;
    box-shadow: inset 0 .1875em .0625em #91a3b7;
}

/*---------------------------------------------------------
                        Login/Registreer
----------------------------------------------------------*/
header form::before{
    content: " ";
    width: 0;
	height: 0;
	border-left: 1em solid transparent;
	border-right: 1em solid transparent;
	border-bottom: 1em solid white;
    display:-webkit-box; /*old prefixed for webkit*/
    display:-moz-box; /*old prefixed for mozilla*/
    display:-ms-flexbox; /*inbetween prefixed for ie*/
    display:-webkit-flex; /*new prefixed for webkit*/
    display:flex; /*new*/
    margin: -.2em 2em 0 auto;
}

form{
    margin-top: -1em;
}

header section{
    margin: .2em .2em 0 0; 
}

legend{
    border-top-left-radius: 1em;
    border-top-right-radius: 1em;
    background-color: white;
    width: 100%;
    padding: .8em 0;
    text-align: center;
    margin-bottom: .8em;
}

#signin-dropdown {
	background-color: rgba(255,255,255, 0.801961);
	border-radius: 1em;
	box-shadow: 0 1px 2px #666666;
	-webkit-box-shadow: 0 1px 2px #666666;
	min-height: 12.5em;
	min-width: 10em;
	position: absolute;
	right: 0;
	display: none;
    margin-top: 1em;
}

#ww_opvragen{
    background-color: rgba(255,255,255, 0.701961);
	border-radius: 1em;
	box-shadow: 0 1px 2px #666666;
	-webkit-box-shadow: 0 1px 2px #666666;
	min-height: 12.5em;
	min-width: 10em;
	position: absolute;
	right: 0;
	display: none;
    margin-top: 1em;
}

#registreren{
   background-color: rgba(255,255,255, 0.701961);
	border-radius: 1em;
	box-shadow: 0 1px 2px #666666;
	-webkit-box-shadow: 0 1px 2px #666666;
	min-height: 12.5em;
	min-width: 8em;
	position: absolute;
	right: 0;
	display: none;
    margin-top: 1em;
}

#registreren fieldset{    
}

@media screen and (max-width: 400px) {
    #registreren fieldset{
        display: flex;
        
    }
}

/*---------------------------------------------------------
                        Footer
----------------------------------------------------------*/
footer{
    background-color: #f7f7f7;
    text-align: center;
    padding: 1em;
}
