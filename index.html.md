<!DOCTYPE html>
<html lang="nl">

    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Boeken overzicht</title>
        <link rel="stylesheet" href="style/style.css">
        <script src="https://use.fontawesome.com/0ccb23d3b9.js"></script>
        <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.6.2/jquery.min.js"></script>
        <script src="js/login.js"></script>
        
    </head>

    <body>
    
        <!-- Header  (Specifies a header for a document or section)-->
        <header>
            <nav>
                <ul>
                    <li> <a href="index.html">
                            <i class="fa fa-book fa-4x"  aria-hidden="true"></i>
                            <span>
                            Verhalen
                            </span>
                        </a> 
                    </li>
                    <li>
                        <a href="#">
                            Transavia
                        </a>
                    </li>
                    <li   class="active-links" id="session"> 
                        <a href="#" id="signin-link">
                           <i class="fa fa-user fa-4x" aria-hidden="true"></i>
                           <span>Login hier
                           </span>
                        </a>
                    </li>
                </ul>
            </nav>
                       <!-- Form: inloggen -->
            <section id="signin-dropdown">
                <form action="#" class="signin">
                    <fieldset class="textbox">
                        <legend>Inloggen</legend>
                        <label class="username">
                            E-mailadres:
                        </label>
                        <input type="email" id="username" name="email" placeholder="vakantie@tansavia.com" required>
                        <label class="password">
                            Wachtwoord:
                        </label>
                        <input type="password" id="password" name="password" placeholder="******" required>
                        <button class="submit button">
                            Inloggen
                        </button>
                    </fieldset>
                    <a href="#" class="w_opvragen">
                        Wachtwoord vergeten?
                    </a>  
                    <a href="#" class="registeer">
                        Een account aanmaken?
                    </a>
                </form>
            </section>
            
            <!-- Form: Wachtwoord vergeten -->
            <section id="ww_opvragen">
            <form action="#" id="w_vergeten">
                <fieldset>
                    <legend>
                        Wachtwoord vergeten?
                    </legend>
                    <label>
                        E-mailadres:
                    </label>
                    <input type="email" name="email"     placeholder="vakantie@tansavia.com" required>
                    <button>
                        Uw wachtwoord aanvragen
                    </button>
                    <button class="back"> 
                        Terug
                    </button>
                </fieldset>
            </form>
            </section>
            
            <!-- Form: registreren -->
            <section id=registreren>    
                <form action="#" >
                    <fieldset>
                        <legend>Registreren</legend>
                        <label>
                            Voornaam:
                        </label>
                        <input type="text" placeholder="Trans" required>
                        <label>
                            Tussenvoegsel:
                        </label>
                        <input type="text" name="name">
                        <label>
                            Naam:
                        </label>
                        <input type="text" name="name" placeholder="Avia">
                        <label>
                            Adres:
                        </label>
                        <input type="text" name="name" placeholder="Straat en huisnummer">
                        <label>
                            Postcode:
                        </label>
                        <input type="text" name="name" placeholder="1234AB">
                        <label>
                            Telefoonnummer:
                        </label>
                        <input type="text" name="name" placeholder="0612345678">
                        <label>
                            E-mailadres:
                        </label>
                        <input type="email" placeholder="vakantie@tansavia.com" required>
                        <label for="password">
                            Wachtwoord:
                        </label>
                        <input type="password" placeholder="******" required>
                        <label>
                            Herhaal uw wachtwoord:
                        </label>
                        <input type="password" name="password" placeholder="******" required>
                        <button class="submit">
                            Registreren
                        </button>
                        <button class="back"> 
                            Terug
                        </button>
                    </fieldset>
                </form>
            </section>
            <img src="images/download%20(1).jpg" alt="Bibliotheek banner">
            <h1> Welke van de 99 verhalen wil jij lezen?</h1>
            </header>
            
            
            <!-- Filter en sorteer-->
            <aside id="f_kader">
              <h3>Uw keuze</h3>
               <button class="f_opvragen">
                    Filter en sorteer
                </button>
                <fieldset class="filter">
                  <legend>
                      Sorteer:
                  </legend>
                  <select> 
                       <option value="new" selected="selected">
                           Meest recent
                       </option>
                       <option value="az">
                          Alfabetisch A_Z
                       </option>
                       <option value="za">
                           Alfabetisch Z_A
                       </option>
                       <option value="likes">
                           Meest gewaardeerd
                       </option>
                       </select>
                       </fieldset>
                       <fieldset  class="filter">
                       <legend>
                            Filter:
                       </legend>                
                       <label>
                           <span>
                               Lengte
                            </span>
                        </label>
                        <label>
                           <input type="checkbox">
                            Tot 5 regels
                        </label>
                        <label>
                          <input type="checkbox">
                           6 tot 12 regels
                        </label>
                        <label> 
                           <input type="checkbox">
                            Meer dan 15 regels
                        </label>
                        <label>
                          <span>
                               Likes
                          </span>
                        </label>
                    
                    <label>
                       <input type="checkbox">
                        Tot 5 likes
                    </label>
                    <label>
                      <input type="checkbox">
                       6 tot 12 likes
                    </label>
                    
                    <label>
                       <input type="checkbox">
                        Meer dan 15 likes
                    </label>
                    <button class="back_f">
                        Sluiten
                    </button>
                    </fieldset>
                    
                </aside>

        <!--  Main: Alle verhalen (Specifies the main content of a document)-->
        <main class="verhalen">
           <button>
                Alle
            </button>
            <button>
                Komedie
            </button>
            <button>
                Politiek
            </button>
            <button>
                Kinderen
            </button>
            <article>
                <a href="nico.html">
                   <img src="images/Verhalen/aanbevolen/nicodijkshoorn.jpg" alt="Nico Dijkshoorn die Maart Smeets imiteert">
                    <h4>Nico Dijkshoorn die Maart Smeets imiteert</h4> 
                </a>
                <time>2011-07-12</time>
                <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="ollebolleke.html">
                   <img src="images/Verhalen/aanbevolen/download.jpg" alt="Ollebolleke"> 
                   <h4>Ollebolleke</h4>
                   
                </a>
                <time>2011-07-11</time>
                    <img  class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/aanbevolen/hongerwinter3.jpg" alt="Hongerwinter">
                   <h4>Hongerwinter</h4>
                   
                </a>
                <time>2011-07-06</time>
                 <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/aanbevolen/6-words.jpg" alt="Six words story">
                   <h4>Six words story</h4>
                   
                </a>
                <time>2011-07-04</time>         
                   <img  class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/verrassing.jpg" alt="">
                   <h4>Verrassing</h4>
                   
                </a>
                <time>2011-07-01</time>
                   <img  class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/beroemd.jpg" alt="Beroemd persoon met zonnebril">
                   <h4>Beroemd</h4>
                   
                </a>
                <time>2011-06-29</time>
                   <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/freudiaans.jpg" alt="Sigmund Freud">
                   <h4>Freudiaans</h4>
                   
                </a>
                <time>2011-06-28</time>
                   <img  class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/vergezocht.jpg" alt="Man met verrekijker">
                   <h4>Vergezocht</h4>
                   
                </a>
                <time>2011-06-27</time>
                   <img  class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/zombies.jpg" alt="zombie">
                   <h4>Zombie</h4>
                   
                </a>
                <time>2011-06-24</time>
                   <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/son.jpg" alt="Klein jongetje">
                </a>
                <h4>Zoon</h4>
                <time>2011-06-22</time>
                <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/frenchman2.jpg" alt="Stereotype fransman">
                   <h4>Steenkolenfrans</h4>
                </a>
                <time>2011-06-21</time>
                <img  class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/photographer-follows-girlfriend-around-the-world-holding-hand-photo-series-10.jpg" alt="Stelletje die handen vast houdt">
                   <h4>Toeristische Route</h4>
                </a>
                <time>2011-06-20</time>
                <img  class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                  <img src="images/Verhalen/blind.jpg" alt="Man die blind is">
                  <h4>Blind</h4>
                  </a>
                  <time>2011-06-17</time>
                  <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/verwarde-man.png" alt="Man die verward is">
                   <h4>Verwarde man</h4>
                </a>
               <time>2011-06-16</time>
               <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/Wat-als-je-plotseling-doof--275x187.jpg" alt="Dove man">
                   <h4>Doof</h4>
                </a>
                <time>2011-06-14</time>
                <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/aanbevolen/6-words.jpg" alt="Six words story">
                   <h4>Six words story</h4>
                </a>
                <time>2011-06-13</time>
                <img class="likes" src="images/like.jpg" alt="Likes..">
            </article>
        
            <!-- Pagination -->
            <nav>
                <ul class="pagination">
                    <li>
                        <a href="#">
                           <span>
                               «
                            </span>
                        </a>
                    </li>
                    <li>
                        <a class="active" href="#">
                        1
                        </a>
                    </li>
                    <li>
                        <a href="#">
                        2
                        </a>
                    </li>
                    <li>
                        <a href="#">
                        3
                        </a>
                    </li>
                    <li>
                        <a href="#">
                        4
                        </a>
                    </li>
                    <li>
                        <a href="#">
                        5
                        </a>   
                    </li>
                    <li>
                        <a href="#">
                        6
                        </a>
                    </li>
                    <li>
                        <a href="#">
                        7
                        </a>
                    </li>
                    <li>
                        <a href="#">
                        8
                        </a>
                    </li>
                    <li>
                        <a href="#">
                        »
                        </a>
                    </li>
                </ul>
            </nav>
        </main>
    
        
        
        <!--  Section: Aanbevolen   -->
        <section class="aanbevolen">
            <h2 class="subtitel">Aanbevolen:</h2>
            <article>
                <a href="nico.html">
                   <img src="images/Verhalen/aanbevolen/nicodijkshoorn.jpg" alt="Nico Dijkshoorn die Maart Smeets imiteert">
                   <h4>Nico Dijkshoorn die Maart Smeets imiteert</h4>
                </a>
                <time>
                       2011-06-10
                   </time>
                   <img class="likes" src="images/like.jpg" alt="33 likes">
            </article>
            <article>
                <a href="ollebolleke.html">
                   <img src="images/Verhalen/aanbevolen/download.jpg" alt="Ollebolleke">
                   <h4>Ollebolleke</h4>
                </a>
                <time>
                       2011-05-09
                   </time>
                   <img class="likes" src="images/like.jpg" alt="30 likes">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/aanbevolen/hongerwinter3.jpg" alt="Hongerwinter">
                   <h4>Hongerwinter</h4>
                </a>
                <time>
                       2011-04-11
                   </time>
                   <img class="likes" src="images/like.jpg" alt="28 likes">
            </article>
            <article>
                <a href="#">
                   <img src="images/Verhalen/aanbevolen/6-words.jpg" alt="Six words story">
                   <h4>Six words story</h4>
                </a>
                   <time>
                       2011-06-12
                   </time>
                   <img class="likes" src="images/like.jpg" alt="25 likes">
            </article>
        </section>
        
        <!-- Footer (Defines a footer for a document or section) -->
        <footer> 
            <small> 
            &copy; 2016 Luisa Braga
            </small>
        </footer>
    </body>

</html>