# RADIENT_pitch_deck[RADIANT - Pitch Deck.htm](https://github.com/user-attachments/files/22987559/RADIANT.-.Pitch.Deck.htm)
<!DOCTYPE html>
<!-- saved from url=(0066)file:///Users/ahmetdemirci/Desktop/RADIANT%20-%20Pitch%20Deck.html -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RADIANT - Pitch Deck</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700;900&family=Cormorant+Garamond:wght@300;400;600&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cormorant Garamond', serif;
            background: linear-gradient(135deg, #0a0e1a 0%, #1a1f2e 50%, #0f1419 100%);
            color: #d4af37;
            overflow-x: hidden;
        }

        .slide {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 4rem 2rem;
            position: relative;
            border-bottom: 2px solid #d4af37;
        }

        .slide::before,
        .slide::after {
            content: '';
            position: absolute;
            width: 80px;
            height: 80px;
            border: 3px solid #d4af37;
        }

        .slide::before {
            top: 20px;
            left: 20px;
            border-right: none;
            border-bottom: none;
        }

        .slide::after {
            bottom: 20px;
            right: 20px;
            border-left: none;
            border-top: none;
        }

        h1 {
            font-family: 'Cinzel', serif;
            font-size: 4rem;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 0.3em;
            color: #d4af37;
            text-shadow: 0 0 30px rgba(212, 175, 55, 0.8),
                         0 0 60px rgba(212, 175, 55, 0.4);
            margin-bottom: 1rem;
            animation: glow 3s ease-in-out infinite;
            text-align: center;
        }

        @keyframes glow {
            0%, 100% {
                text-shadow: 0 0 30px rgba(212, 175, 55, 0.8),
                            0 0 60px rgba(212, 175, 55, 0.4);
            }
            50% {
                text-shadow: 0 0 40px #d4af37,
                            0 0 80px rgba(212, 175, 55, 0.6);
            }
        }

        h2 {
            font-family: 'Cinzel', serif;
            font-size: 2.5rem;
            font-weight: 700;
            color: #d4af37;
            text-transform: uppercase;
            letter-spacing: 0.2em;
            margin-bottom: 2rem;
            border-bottom: 3px solid #d4af37;
            padding-bottom: 1rem;
            text-align: center;
        }

        h3 {
            font-family: 'Cinzel', serif;
            font-size: 1.8rem;
            color: #d4af37;
            margin-bottom: 1.5rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            text-align: center;
        }

        p, li {
            font-size: 1.2rem;
            line-height: 1.8;
            color: #c9b28a;
            max-width: 900px;
            margin: 0 auto;
        }

        .tagline {
            font-family: 'Cinzel', serif;
            font-size: 2rem;
            font-style: italic;
            color: #ffffff;
            text-shadow: 0 0 20px rgba(212, 175, 55, 0.6);
            margin: 2rem 0;
            letter-spacing: 0.1em;
            text-align: center;
        }

        .character-image {
            width: 100%;
            max-width: 700px;
            height: auto;
            border: 5px solid #d4af37;
            box-shadow: 0 0 40px rgba(212, 175, 55, 0.5);
            margin: 2rem auto 1rem;
            display: block;
            animation: fadeIn 1.5s ease-in;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .content-box {
            background: rgba(26, 31, 46, 0.9);
            border: 3px solid #d4af37;
            padding: 2.5rem;
            margin: 1rem auto 2rem;
            max-width: 900px;
            box-shadow: 0 0 40px rgba(212, 175, 55, 0.3);
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin: 3rem auto;
            max-width: 1000px;
        }

        .stat-box {
            background: linear-gradient(145deg, #1a1f2e, #0f1419);
            border: 3px solid #d4af37;
            padding: 2rem;
            text-align: center;
        }

        .stat-number {
            font-family: 'Cinzel', serif;
            font-size: 2.5rem;
            font-weight: 900;
            color: #d4af37;
            text-shadow: 0 0 20px rgba(212, 175, 55, 0.8);
        }

        .stat-label {
            font-size: 1rem;
            color: #c9b28a;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            margin-top: 0.5rem;
        }

        ul {
            list-style: none;
            padding: 0;
            text-align: left;
        }

        li {
            padding: 0.8rem 0;
            border-bottom: 1px solid rgba(212, 175, 55, 0.3);
        }

        li::before {
            content: '◆';
            color: #d4af37;
            font-weight: bold;
            margin-right: 1rem;
        }

        strong {
            color: #d4af37;
            font-weight: 600;
        }

        .synopsis-text {
            text-align: justify;
            font-size: 1.1rem;
            line-height: 1.9;
        }

        @media (max-width: 768px) {
            h1 { font-size: 2.5rem; }
            h2 { font-size: 2rem; }
            h3 { font-size: 1.5rem; }
            p, li { font-size: 1rem; }
            .tagline { font-size: 1.5rem; }
        }
    </style>
</head>
<body>
    <div class="slide">
        <h1 style="font-size: 5rem;">RADIANT</h1>
        <img src="./RADIANT - Pitch Deck_files/grace-carter.png" alt="Grace Carter - The Radiant" class="character-image" style="max-width: 500px; margin: 2rem auto;">
        <p class="tagline">"She was poisoned by lies. Now she paints the truth."</p>
        <img src="./RADIANT - Pitch Deck_files/Subject.png" alt="Radiant Icon - Skeleton Hand with Paintbrush" style="max-width: 300px; margin: 2rem auto; display: block;">
        <p style="margin-top: 2rem; font-size: 1.3rem; text-align: center;">Based on the true story of the Radium Girls of 1928</p>
    </div>

    <div class="slide">
        <h2>The Premise</h2>
        <div class="content-box">
            <p style="font-size: 1.5rem; text-align: center; line-height: 2;">
                She painted glowing watch dials for a living—with radiant poison. They told her it was safe. Now she uses that same deadly light to expose the lies that killed her friends, but every brushstroke brings her closer to becoming something that is no longer human.
            </p>
        </div>
    </div>

    <div class="slide">
        <img src="./RADIANT - Pitch Deck_files/Subject(1).png" alt="Radiant Icon" style="max-width: 400px; margin: 2rem auto; display: block;">
        <div class="content-box synopsis-text">
            <p><strong>1925, New Jersey.</strong> Grace Carter paints watch dials with glowing radium. She and her friends shimmer like goddesses under blacklights—the hottest act in every jazz club. Corporate America loves them. Life has never burned brighter.</p>
            
            <p style="margin-top: 1rem;">Then Katherine's jaw falls off at dinner.</p>
            
            <p style="margin-top: 1rem;">Grace's best friend Molly becomes the fifteenth girl to die in three years. The company calls it "hysteria." Doctors call them liars. Grace uses her contaminated paintbrush on her own medical file—and hidden words glow green: <em>"Radium poisoning. Terminal. Company knew."</em></p>
            
            <p style="margin-top: 1rem;">Her paintbrush doesn't just glow. <strong>It exposes lies.</strong></p>
            
            <p style="margin-top: 1rem;">Grace and four dying women sue the most powerful corporation in America. They're dying in real-time—Albina finishes her testimony, then dies on the stand. They win the lawsuit. They change history. But only Grace survives to see it.</p>
            
            <p style="margin-top: 1rem;">Because Dr. Vile—the charming scientist who poisoned them—has one final experiment: <strong>a radium network spanning the Eastern Seaboard. 50 million people. 48 hours.</strong></p>
            
            <p style="margin-top: 1rem;">He'll prove evolution works. Or kill everyone trying.</p>
            
            <p style="margin-top: 1rem;">Grace has a choice: let him win, or become the monster he always said she could be.</p>
            
            <p style="margin-top: 1rem;">She paints her entire body. Absorbs every drop of radium. Saves 50 million lives.</p>
            
            <p style="margin-top: 1rem;">But the cost? She becomes <strong>pure light</strong>—untouchable, unkillable, inhuman. One touch poisons everyone she loves. So she walks into the Arctic and doesn't look back.</p>
            
            <p style="margin-top: 1rem;"><strong>97 years later,</strong> she wakes up.</p>
            
            <p style="margin-top: 1rem;">The world has changed. Corporations haven't. And her paintbrush still glows.</p>
            
            <p style="margin-top: 1rem;"><em>"Then it's time to paint the truth again."</em></p>
        </div>
    </div>

    <div class="slide">
        <h2>Grace Carter</h2>
        <div class="content-box">
            <p style="margin-top: 1.5rem; font-size: 1.5rem; line-height: 2;">
                Grace Carter's paintbrush reveals truth. Corporate lies glow green in plain sight, hidden documents pulse with light. Nothing stays buried.
            </p>
        </div>
    </div>

    <div class="slide">
        <img src="./RADIANT - Pitch Deck_files/dr-vile.png" alt="Dr. Phineas Vile" class="character-image" style="max-width: 500px; margin-top: 2rem;">
        <h2 style="margin-top: 1.5rem;">Dr. Phineas Vile</h2>
        <div class="content-box">
            <p style="font-size: 1.3rem; font-style: italic; color: #d4af37; text-align: center;">"They call it poisoning. I call it evolution. The evolved don't die—they radiate."</p>
            <p style="margin-top: 1.5rem;">
                Dr. Phineas Vile believes he's humanity's savior—he's built a poison distribution network across the Eastern Seaboard. 50 million people. 48 hours. He'll kill 99% to prove the 1% can evolve.
            </p>
            <p style="margin-top: 1.5rem;">
                <strong>His weapon:</strong> Radium distribution network across Eastern Seaboard<br>
                <strong>His threat:</strong> 50 million people poisoned in 48 hours<br>
                <strong>His belief:</strong> "Let's see who evolves."
            </p>
        </div>
    </div>

    <div class="slide">
        <h2>The Five</h2>
        <div class="content-box">
            <p style="text-align: center; font-size: 1.3rem; margin-bottom: 2rem;">
                Grace joins four other poisoned women—together as "The GLOW Team"—in a lawsuit that changed history:
            </p>
            <ul style="max-width: 700px; margin: 2rem auto;">
                <li><strong>Grace Fryer</strong> – The leader who organized the lawsuit</li>
                <li><strong>Katherine Schaub</strong> – Kept spirits up, died laughing</li>
                <li><strong>Quinta McDonald</strong> – Dreamed of Paris she'd never see</li>
                <li><strong>Albina Larice</strong> – Died mid-testimony but finished her sentence</li>
                <li><strong>Edna Hussman</strong> – Just 18, the youngest to fall</li>
            </ul>
            <p style="margin-top: 2rem; text-align: center; font-size: 1.2rem; color: #d4af37;">
                <strong>They won the lawsuit. They changed labor law forever.</strong>
            </p>
        </div>
    </div>

    <div class="slide">
        <h2>Box Office Potential</h2>
        <div class="content-box" style="margin-bottom: 2rem;">
            <h3>The Proven Market</h3>
            <p style="margin-bottom: 1.5rem;">Female-led superhero films that connect culturally exceed $800M:</p>
            <p style="margin-bottom: 0.5rem;">• Black Panther: $1.347B (cultural moment + spectacle)</p>
            <p style="margin-bottom: 0.5rem;">• Captain Marvel: $1.128B (powerful female hero)</p>
            <p style="margin-bottom: 0.5rem;">• Wonder Woman: $822M (female-led origin)</p>
            <p style="margin-top: 1.5rem;"><strong>RADIANT delivers all three PLUS true story awards credibility and 100% studio ownership.</strong></p>
        </div>
        
        <div class="stats">
            <div class="stat-box">
                <div class="stat-number">$850M-1.1B</div>
                <div class="stat-label">Film 1</div>
            </div>
            <div class="stat-box">
                <div class="stat-number">$1B-1.3B</div>
                <div class="stat-label">Film 2</div>
            </div>
            <div class="stat-box">
                <div class="stat-number">$900M-1.3B</div>
                <div class="stat-label">Film 3</div>
            </div>
            <div class="stat-box">
                <div class="stat-number">$2.75B-3.7B</div>
                <div class="stat-label">Trilogy Total</div>
            </div>
        </div>
        
        <div class="content-box" style="margin-top: 2rem;">
            <p style="text-align: center; font-style: italic; margin-bottom: 2rem;">Conservative-to-optimistic range based on comparable female-led superhero performance.</p>
            
            <h3>Why RADIANT Stands Out</h3>
            <ul>
                <li><strong>Cultural relevance:</strong> Corporate accountability and truth vs. lies resonate in current climate</li>
                <li><strong>Market proof:</strong> Barbie ($1.4B) and Black Panther ($1.3B) show audience appetite for culturally significant blockbusters</li>
                <li><strong>Awards potential:</strong> True story foundation positions for Oscar consideration</li>
                <li><strong>100% studio ownership:</strong> Public domain source, no rights-holder profit sharing</li>
                <li><strong>Merchandising advantage:</strong> Glow-in-the-dark visual brand</li>
            </ul>
            <p style="margin-top: 2rem; text-align: center; font-size: 1.2rem;">
                <strong>Production budget: $600M trilogy</strong><br>
                <strong>Box office projection: $2.75B-3.7B</strong>
            </p>
            <p style="margin-top: 1.5rem; text-align: center; font-size: 1.2rem;">
                This isn't just a trilogy. It's a movement.
            </p>
        </div>
    </div>

    <div class="slide">
        <h2>Why Now?</h2>
        <div class="content-box">
            <h3>Cultural Relevance</h3>
            <ul>
                <li><strong>Corporate Accountability:</strong> Boeing whistleblowers, Norfolk Southern derailment, pandemic worker exploitation—audiences demand stories where corporations are held accountable</li>
                <li><strong>Medical Gaslighting:</strong> Women told they're "hysterical" while actually sick</li>
                <li><strong>Truth vs. Lies:</strong> Hero who literally exposes truth in misinformation era</li>
                <li><strong>Female Empowerment:</strong> Post-Barbie demand for feminist stories with edge</li>
            </ul>
            
            <h3 style="margin-top: 3rem;">Unique Advantages</h3>
            <ul>
                <li><strong>100% Studio Ownership:</strong> Public domain = no profit-sharing</li>
                <li><strong>True Story:</strong> Awards credibility + educational market</li>
                <li><strong>Visual Brand:</strong> Art Deco + glowing radium = instant recognition</li>
                <li><strong>Merchandising:</strong> Glow-in-the-dark toys sell themselves</li>
            </ul>
        </div>
    </div>

    <div class="slide">
        <h2>The Trilogy</h2>
        <div class="content-box">
            <h3>Film 1: RADIANT (1925-1928)</h3>
            <p>Origin story. Grace transforms into living light, exiles herself. <strong>Budget: $150M</strong></p>
            
            <h3 style="margin-top: 2rem;">Film 2: RADIANT: LEGACY (2025)</h3>
            <p>Grace awakens, faces tech billionaire Vile with orbital satellite. Discovers multiverse. <strong>Budget: $200M</strong></p>
            
            <h3 style="margin-top: 2rem;">Film 3: RADIANT: INFINITE</h3>
            <p>Infinite Viles unite. Grace recruits alternate Graces. Becomes eternal guardian of truth. <strong>Budget: $250M</strong></p>
        </div>
    </div>

    <div class="slide">
        <h1 style="font-size: 3.5rem;">RADIANT</h1>
        <p class="tagline">"The Truth Glows"</p>
        
        <div class="stats" style="margin-top: 4rem;">
            <div class="stat-box">
                <div class="stat-number">$2.75B-3.7B</div>
                <div class="stat-label">Franchise Potential</div>
            </div>
            <div class="stat-box">
                <div class="stat-number">100%</div>
                <div class="stat-label">Studio Ownership</div>
            </div>
        </div>
        
        <p style="margin-top: 3rem; font-size: 1rem; text-align: center; font-style: italic;">
            Based on the true story of the Radium Girls, whose 1928 lawsuit established that employers are responsible for worker safety.
        </p>
        
        <p style="margin-top: 2rem; text-align: center; font-size: 1.3rem; color: #d4af37;">
            <strong>This isn't just a franchise. It's a movement.</strong>
        </p>
        
        <p style="margin-top: 2rem; text-align: center; font-size: 0.9rem; font-style: italic; opacity: 0.8;">
            Comprehensive franchise bible available upon request
        </p>
        
        <p style="margin-top: 2rem; font-size: 1.3rem; letter-spacing: 0.2em; text-align: center;">
            © 2025 AYLA DEMIRCI
        </p>
        
        <img src="./RADIANT - Pitch Deck_files/Subject(1).png" alt="Radiant Brand Icon" style="max-width: 250px; margin: 3rem auto 0; display: block; opacity: 0.9;">
    </div>

</body></html>
