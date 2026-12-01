# GitBurger 
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Kertis Malavolti - CV | Recherche de stage BTS CIEL</title>

    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            background: #e8edf2;
            font-family: Arial, sans-serif;
            font-size: 15px;
            line-height: 1.5;
            color: #243348;
        }

        .cv {
            max-width: 950px;
            margin: 30px auto;
            background: white;
            box-shadow: 0 10px 40px #142b4020;
        }

        /* EN-TÊTE */

        header {
            background: #10283e;
            color: white;
            padding: 28px 34px;
        }

        h1 {
            font-size: 36px;
            margin: 0;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        header p {
            margin: 4px 0;
        }

        .avatar {
            width: 75px;
            height: 75px;
            border: 2px solid #82c9cc;
            border-radius: 50%;
            display: grid;
            place-items: center;
            font-size: 25px;
            float: right;
        }

        /* BANDEAU RECHERCHE DE STAGE */

        .stage {
            background: #087e83;
            color: white;
            padding: 20px 34px;
            border-left: 6px solid #5eead4;
        }

        .stage strong {
            font-size: 24px;
            letter-spacing: 1px;
        }

        .stage p {
            margin: 5px 0;
        }

        .stage-dates {
            display: inline-block;
            margin-top: 8px;
            padding: 6px 12px;
            background: rgba(255, 255, 255, 0.15);
            border-radius: 5px;
        }

        /* ORGANISATION DU CV */

        .layout {
            display: grid;
            grid-template-columns: 30% 70%;
        }

        aside {
            background: #edf3f6;
            padding: 24px;
        }

        main {
            padding: 24px 30px;
        }

        h2 {
            font-size: 16px;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-bottom: 2px solid #087e83;
            padding-bottom: 7px;
            margin: 24px 0 12px;
        }

        h2:first-child {
            margin-top: 0;
        }

        h2 i {
            margin-right: 7px;
            color: #087e83;
        }

        h3 {
            font-size: 15px;
            margin: 12px 0 3px;
        }

        p {
            margin: 5px 0 9px;
        }

        small {
            color: #526579;
        }

        a {
            color: inherit;
            text-decoration: none;
            overflow-wrap: anywhere;
        }

        a:hover {
            color: #087e83;
            text-decoration: underline;
        }

        ul {
            padding-left: 18px;
            margin: 5px 0 12px;
        }

        li {
            margin-bottom: 4px;
        }

        /* CONTACT */

        .contact p {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 12px;
        }

        .contact i {
            color: #087e83;
            width: 16px;
        }

        /* COMPÉTENCES */

        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin: 10px 0;
        }

        .skill {
            background: #dcebed;
            color: #14565b;
            padding: 5px 10px;
            border-radius: 5px;
            font-size: 12px;
            font-weight: bold;
        }

        .experience {
            border-left: 2px solid #087e83;
            padding-left: 14px;
            margin-bottom: 18px;
        }

        /* BOUTON PDF */

        .print {
            display: block;
            margin: 20px auto;
            padding: 12px 24px;
            border: none;
            border-radius: 6px;
            background: #10283e;
            color: white;
            font-size: 15px;
            cursor: pointer;
        }

        .print:hover {
            background: #087e83;
        }

        /* VERSION MOBILE */

        @media (max-width: 650px) {
            .layout {
                grid-template-columns: 1fr;
            }

            header, .stage {
                padding: 20px;
            }

            h1 {
                font-size: 28px;
            }

            .cv {
                margin: 0;
            }

            .stage strong {
                font-size: 19px;
            }
        }

        /* IMPRESSION PDF */

        @page {
            size: A4;
            margin: 0;
        }

        @media print {
            body {
                background: white;
                font-size: 10pt;
                line-height: 1.35;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }

            .cv {
                margin: 0;
                max-width: none;
                box-shadow: none;
            }

            .layout {
                grid-template-columns: 30% 70%;
            }

            header {
                padding: 17px 25px;
            }

            .stage {
                padding: 12px 25px;
            }

            aside, main {
                padding: 17px;
            }

            h2 {
                margin: 13px 0 7px;
                font-size: 12px;
            }

            h3 {
                font-size: 11pt;
                margin: 7px 0 2px;
            }

            p {
                margin: 3px 0 5px;
            }

            h1 {
                font-size: 28px;
            }

            .stage strong {
                font-size: 18px;
            }

            .print {
                display: none;
            }

            section, .experience {
                break-inside: avoid;
            }
        }
    </style>
</head>

<body>

    <article class="cv">

        <!-- IDENTITÉ -->

        <header>

            <div class="avatar">KM</div>

            <h1>Kertis Malavolti</h1>

            <p>
                Étudiant en BTS CIEL
            </p>

            <p>
                Cybersécurité, Informatique et Réseaux, Électronique
            </p>

            <p>
                Option B : Électronique et Réseaux
            </p>

            <p>
                <i class="fa-solid fa-graduation-cap"></i>
                Campus La Salle - Avignon
            </p>

        </header>

        <!-- RECHERCHE DE STAGE -->

        <div class="stage">

            <strong>
                <i class="fa-solid fa-briefcase"></i>
                RECHERCHE DE STAGE
            </strong>

            <p>
                Stage de première année de BTS CIEL
            </p>

            <p>
                Électronique • Réseaux informatiques • Systèmes embarqués
            </p>

            <!-- MODIFIER LES DATES ET LA DURÉE ICI -->

            <div class="stage-dates">

                <i class="fa-regular fa-calendar-days"></i>

                Du XX/XX/2027 au XX/XX/2027

                | Durée : X semaines

            </div>

        </div>

        <div class="layout">

            <!-- COLONNE DE GAUCHE -->

            <aside>

                <section class="contact">

                    <h2>
                        <i class="fa-solid fa-address-card"></i>
                        Contact
                    </h2>

                    <p>
                        <i class="fa-solid fa-location-dot"></i>
                        Avignon, France
                    </p>

                    <p>
                        <i class="fa-solid fa-phone"></i>

                        <a href="tel:+33624212230">
                            06 24 21 22 30
                        </a>
                    </p>

                    <p>
                        <i class="fa-solid fa-envelope"></i>

                        <a href="mailto:kertismalavolti@yahoo.com">
                            kertismalavolti@yahoo.com
                        </a>
                    </p>

                    <p>
                        <i class="fa-brands fa-github"></i>

                        <a href="https://github.com/kertismalavolti-arch"
                           target="_blank">
                            Mon GitHub
                        </a>
                    </p>

                    <p>
                        <i class="fa-solid fa-globe"></i>

                        <a href="https://kertismalavolti-arch.github.io/CV-Kertis-Malavolti/cv.html"
                           target="_blank">
                            Mon CV en ligne
                        </a>
                    </p>

                    <!-- Ajouter le permis si nécessaire -->

                    <!--
                    <p>
                        <i class="fa-solid fa-car"></i>
                        Permis B - Véhiculé
                    </p>
                    -->

                </section>

                <!-- LANGAGES INFORMATIQUES -->

                <section>

                    <h2>
                        <i class="fa-solid fa-code"></i>
                        Langages
                    </h2>

                    <div class="skills">

                        <span class="skill">C</span>
                        <span class="skill">C++</span>
                        <span class="skill">Python</span>
                        <span class="skill">HTML</span>
                        <span class="skill">CSS</span>
                        <span class="skill">JavaScript</span>
                        <span class="skill">Bash</span>

                    </div>

                </section>

                <!-- OUTILS -->

                <section>

                    <h2>
                        <i class="fa-solid fa-laptop-code"></i>
                        Outils
                    </h2>

                    <div class="skills">

                        <span class="skill">Arduino IDE</span>
                        <span class="skill">VS Code</span>
                        <span class="skill">GitHub</span>
                        <span class="skill">Linux</span>
                        <span class="skill">Windows</span>
                        <span class="skill">PlatformIO</span>

                    </div>

                </section>

                <!-- SAVOIR-ÊTRE -->

                <section>

                    <h2>
                        <i class="fa-solid fa-users"></i>
                        Savoir-être
                    </h2>

                    <ul>
                        <li>Travail en équipe</li>
                        <li>Autonomie</li>
                        <li>Rigueur</li>
                        <li>Organisation</li>
                        <li>Curiosité technique</li>
                        <li>Capacité d'adaptation</li>
                        <li>Sens de l'observation</li>
                    </ul>

                </section>

                <!-- LANGUES -->

                <section>

                    <h2>
                        <i class="fa-solid fa-language"></i>
                        Langues
                    </h2>

                    <p>
                        <strong>Français</strong><br>
                        Langue maternelle
                    </p>

                    <p>
                        <strong>Anglais</strong><br>
                        Niveau B2
                    </p>

                </section>

                <!-- CENTRES D'INTÉRÊT -->

                <section>

                    <h2>
                        <i class="fa-solid fa-heart"></i>
                        Centres d'intérêt
                    </h2>

                    <p>
                        <strong>
                            <i class="fa-solid fa-futbol"></i>
                            Sport
                        </strong>
                    </p>

                    <p>
                        Deux saisons en U20 régionale au FC Avignon.
                        Pratique du basket et de la boxe en loisir.
                    </p>

                    <p>
                        <strong>
                            <i class="fa-solid fa-gamepad"></i>
                            Jeux vidéo
                        </strong>
                    </p>

                    <p>
                        Passionné par les jeux vidéo et leur développement.
                    </p>

                    <p>
                        <strong>
                            <i class="fa-solid fa-microchip"></i>
                            Technologies
                        </strong>
                    </p>

                    <p>
                        Informatique, électronique, intelligence artificielle
                        et nouvelles technologies.
                    </p>

                    <p>
                        <strong>
                            <i class="fa-solid fa-film"></i>
                            Animation
                        </strong>
                    </p>

                    <p>
                        Films d'animation et création numérique.
                    </p>

                </section>

            </aside>

            <!-- COLONNE PRINCIPALE -->

            <main>

                <!-- PROFIL PROFESSIONNEL -->

                <section>

                    <h2>
                        <i class="fa-solid fa-user"></i>
                        Profil professionnel
                    </h2>

                    <p>
                        Actuellement étudiant en première année de BTS CIEL,
                        option Électronique et Réseaux, je suis à la recherche
                        d'un stage afin de mettre en pratique mes connaissances
                        et de développer mes compétences techniques.
                    </p>

                    <p>
                        Passionné par l'informatique et les nouvelles
                        technologies, je souhaite découvrir le fonctionnement
                        d'une entreprise et participer à des projets concrets
                        dans les domaines de l'électronique, des réseaux
                        informatiques et des systèmes embarqués.
                    </p>

                    <p>
                        Curieux, motivé et rigoureux, je suis prêt à m'investir
                        pleinement dans les missions qui me seront confiées.
                    </p>

                </section>

                <!-- DOMAINES DE STAGE -->

                <section>

                    <h2>
                        <i class="fa-solid fa-bullseye"></i>
                        Domaines de stage recherchés
                    </h2>

                    <div class="skills">

                        <span class="skill">Électronique</span>

                        <span class="skill">Réseaux informatiques</span>

                        <span class="skill">Systèmes embarqués</span>

                        <span class="skill">Maintenance informatique</span>

                        <span class="skill">Maintenance électronique</span>

                        <span class="skill">Télécommunications</span>

                        <span class="skill">Développement informatique</span>

                        <span class="skill">Objets connectés - IoT</span>

                    </div>

                </section>

                <!-- FORMATIONS -->

                <section>

                    <h2>
                        <i class="fa-solid fa-graduation-cap"></i>
                        Formation
                    </h2>

                    <div class="experience">

                        <h3>
                            BTS CIEL - Option B : Électronique et Réseaux
                        </h3>

                        <small>
                            2026 - 2028 | Campus La Salle - Avignon
                        </small>

                        <p>
                            Cybersécurité, Informatique et Réseaux, Électronique.
                        </p>

                        <ul>
                            <li>Étude des systèmes électroniques.</li>
                            <li>Programmation informatique.</li>
                            <li>Étude des réseaux informatiques.</li>
                            <li>Analyse des signaux électriques.</li>
                        </ul>

                    </div>

                    <div class="experience">

                        <h3>Licence Informatique</h3>

                        <small>
                            2024 - 2026 | Avignon Université - CERI
                        </small>

                        <p>
                            Algorithmique, programmation, systèmes
                            d'exploitation et mathématiques appliquées
                            à l'informatique.
                        </p>

                    </div>

                    <div class="experience">

                        <h3>Baccalauréat général</h3>

                        <small>
                            2024 | Lycée René Char - Avignon
                        </small>

                    </div>

                </section>

                <!-- COMPÉTENCES TECHNIQUES -->

                <section>

                    <h2>
                        <i class="fa-solid fa-microchip"></i>
                        Compétences techniques
                    </h2>

                    <h3>Électronique</h3>

                    <ul>
                        <li>Analyse de signaux électriques.</li>
                        <li>Étude des signaux sinusoïdaux.</li>
                        <li>Notions de fréquence, période et déphasage.</li>
                        <li>Circuits logiques et bascules JK.</li>
                        <li>Initiation aux systèmes électroniques.</li>
                    </ul>

                    <h3>Informatique et programmation</h3>

                    <ul>
                        <li>Programmation en C et C++.</li>
                        <li>Algorithmique et structures de données.</li>
                        <li>Programmation orientée objet.</li>
                        <li>Création de pages web en HTML et CSS.</li>
                        <li>Utilisation de Linux et scripts Bash.</li>
                    </ul>

                    <h3>Systèmes embarqués</h3>

                    <ul>
                        <li>Initiation à la programmation Arduino.</li>
                        <li>Commande de LED et de boutons poussoirs.</li>
                        <li>Gestion des temporisations.</li>
                        <li>Utilisation des fonctions delay() et millis().</li>
                    </ul>

                    <h3>Réseaux informatiques</h3>

                    <ul>
                        <li>Découverte des architectures réseaux.</li>
                        <li>Apprentissage des réseaux dans le cadre du BTS.</li>
                    </ul>

                </section>

                <!-- PROJETS -->

                <section>

                    <h2>
                        <i class="fa-solid fa-diagram-project"></i>
                        Projets et réalisations
                    </h2>

                    <div class="experience">

                        <h3>Programmation Arduino</h3>

                        <p>
                            Réalisation de programmes permettant de commander
                            des LED, de gérer des temporisations et d'interagir
                            avec des boutons poussoirs.
                        </p>

                    </div>

                    <div class="experience">

                        <h3>Développement d'un CV numérique</h3>

                        <p>
                            Conception et développement d'un CV en HTML et CSS,
                            adapté aux ordinateurs et aux smartphones.
                            Hébergement et publication avec GitHub Pages.
                        </p>

                    </div>

                    <div class="experience">

                        <h3>Projets de programmation C/C++</h3>

                        <p>
                            Réalisation de programmes utilisant les tableaux,
                            les pointeurs, les listes chaînées, les piles,
                            les arbres et la programmation orientée objet.
                        </p>

                    </div>

                </section>

                <!-- EXPÉRIENCES PROFESSIONNELLES -->

                <section>

                    <h2>
                        <i class="fa-solid fa-briefcase"></i>
                        Expériences professionnelles
                    </h2>

                    <div class="experience">

                        <h3>Serveur - Restaurant Le Vintage</h3>

                        <small>
                            2025 - 2026 | Avignon
                        </small>

                        <p>
                            Contrats saisonniers et contrat étudiant.
                        </p>

                        <ul>
                            <li>Accueil et relation avec la clientèle.</li>
                            <li>Organisation et gestion des priorités.</li>
                            <li>Travail en équipe.</li>
                            <li>Adaptation aux périodes de forte activité.</li>
                        </ul>

                    </div>

                    <div class="experience">

                        <h3>Runner - Le Grand Café Barretta</h3>

                        <small>
                            Juin - Août 2024 et Juin - Août 2025
                        </small>

                        <ul>
                            <li>Coordination avec les équipes de restauration.</li>
                            <li>Rapidité et efficacité dans le service.</li>
                            <li>Gestion du stress et des imprévus.</li>
                            <li>Respect des consignes professionnelles.</li>
                        </ul>

                    </div>

                </section>

            </main>

        </div>

    </article>

    <!-- BOUTON TÉLÉCHARGEMENT PDF -->

    <button class="print" onclick="window.print()">

        <i class="fa-solid fa-file-pdf"></i>

        Télécharger / Imprimer mon CV

    </button>

</body>
</html>
