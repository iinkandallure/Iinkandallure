<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Beige Beauty Studio | Book Online</title>
  <meta name="description" content="Book beauty appointments online. Beige + white luxury salon website with services, pricing, and booking form." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;600&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg: #ffffff;
      --paper: #fbf7f2;      /* soft beige */
      --beige: #e8dccf;      /* beige accent */
      --sand: #d6c3b3;       /* deeper beige */
      --ink: #1f1f1f;
      --muted: #6a6a6a;
      --line: rgba(31,31,31,0.10);
      --shadow: 0 14px 35px rgba(0,0,0,0.08);
      --radius: 18px;
      --max: 1120px;
    }

    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      color:var(--ink);
      background:linear-gradient(180deg, var(--paper) 0%, var(--bg) 35%);
    }
    a{color:inherit}
    img{max-width:100%; display:block}

    /* Layout */
    .container{max-width:var(--max); margin:0 auto; padding:0 18px}
    .section{padding:72px 0}
    .grid{display:grid; gap:18px}
    .card{
      background:rgba(255,255,255,0.85);
      border:1px solid var(--line);
      border-radius:var(--radius);
      box-shadow: var(--shadow);
      overflow:hidden;
    }
    .pill{
      display:inline-flex; gap:10px; align-items:center;
      padding:10px 14px;
      border-radius:999px;
      border:1px solid var(--line);
      background:rgba(255,255,255,0.65);
      font-size:13px;
      color:var(--muted);
      backdrop-filter: blur(8px);
    }
    .h1{
      font-family: "Playfair Display", serif;
      font-size: clamp(34px, 4vw, 58px);
      line-height: 1.05;
      margin: 14px 0 10px;
      letter-spacing: -0.5px;
    }
    .h2{
      font-family: "Playfair Display", serif;
      font-size: clamp(26px, 3vw, 36px);
      margin: 0 0 10px;
      letter-spacing:-0.2px;
    }
    .p{color:var(--muted); line-height:1.7; margin:0}
    .small{font-size:13px; color:var(--muted)}
    .btn{
      display:inline-flex; align-items:center; justify-content:center;
      gap:10px;
      padding:12px 16px;
      border-radius:999px;
      border:1px solid var(--line);
      text-decoration:none;
      font-weight:600;
      transition:transform .12s ease, background .12s ease, border-color .12s ease;
      cursor:pointer;
      user-select:none;
      background: rgba(255,255,255,0.8);
    }
    .btn:hover{transform:translateY(-1px)}
    .btn.primary{
      background: linear-gradient(180deg, var(--beige), var(--sand));
      border-color: rgba(31,31,31,0.14);
    }
    .btn.primary:hover{filter:saturate(1.03)}
    .btn.ghost{background:transparent}

    /* Header */
    header{
      position:sticky; top:0; z-index:50;
      background: rgba(251, 247, 242, 0.70);
      backdrop-filter: blur(10px);
      border-bottom:1px solid var(--line);
    }
    .nav{
      display:flex; align-items:center; justify-content:space-between;
      padding:12px 0;
    }
    .brand{
      display:flex; align-items:center; gap:10px;
      text-decoration:none;
      font-weight:700;
    }
    .logo{
      width:34px; height:34px; border-radius:10px;
      background: radial-gradient(circle at 30% 30%, #fff 0%, var(--beige) 35%, var(--sand) 100%);
      border:1px solid rgba(31,31,31,0.12);
      box-shadow: 0 8px 18px rgba(0,0,0,0.08);
    }
    .navlinks{
      display:flex; align-items:center; gap:16px;
    }
    .navlinks a{
      text-decoration:none;
      font-size:14px;
      color:var(--muted);
      padding:8px 10px;
      border-radius:999px;
    }
    .navlinks a:hover{background: rgba(255,255,255,0.65); color:var(--ink)}
    .nav-cta{display:flex; gap:10px; align-items:center}

    /* Mobile menu */
    .burger{display:none}
    @media (max-width: 920px){
      .navlinks{display:none}
      .burger{display:inline-flex}
      .mobile{
        display:none;
        padding:12px 0 18px;
      }
      .mobile a{
        display:block;
        padding:12px 12px;
        margin:6px 0;
        border-radius:14px;
        border:1px solid var(--line);
        background: rgba(255,255,255,0.75);
        text-decoration:none;
        color:var(--ink);
        font-weight:600;
      }
      .mobile .row{display:flex; gap:10px; flex-wrap:wrap; margin-top:10px}
    }

    /* Hero */
    .hero{
      padding: 54px 0 24px;
    }
    .hero-wrap{
      display:grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap:18px;
      align-items:stretch;
    }
    @media (max-width: 920px){ .hero-wrap{grid-template-columns:1fr} }

    .hero-left{padding:26px}
    .hero-right{
      position:relative;
      min-height: 420px;
      background:
        radial-gradient(circle at 20% 20%, rgba(255,255,255,0.9) 0%, rgba(255,255,255,0.3) 45%, rgba(255,255,255,0.0) 60%),
        linear-gradient(180deg, rgba(232,220,207,0.9), rgba(214,195,179,0.55));
      border-radius: var(--radius);
      border: 1px solid var(--line);
      box-shadow: var(--shadow);
      overflow:hidden;
    }
    .hero-right::after{
      content:"";
      position:absolute; inset:0;
      background:
        radial-gradient(circle at 80% 30%, rgba(255,255,255,0.8) 0%, rgba(255,255,255,0.0) 50%),
        radial-gradient(circle at 30% 75%, rgba(255,255,255,0.55) 0%, rgba(255,255,255,0.0) 55%);
      pointer-events:none;
    }
    .hero-tiles{
      position:absolute; inset:18px;
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap:12px;
      align-content:end;
    }
    .tile{
      background: rgba(255,255,255,0.72);
      border:1px solid var(--line);
      border-radius: 16px;
      padding:14px;
      min-height: 118px;
      backdrop-filter: blur(10px);
    }
    .tile b{display:block; margin-bottom:6px}
    .tile span{color:var(--muted); font-size:13px; line-height:1.45}
    .actions{display:flex; gap:12px; flex-wrap:wrap; margin-top:18px}
    .stats{display:flex; gap:14px; flex-wrap:wrap; margin-top:18px}
    .stat{
      background: rgba(255,255,255,0.65);
      border:1px solid var(--line);
      border-radius: 16px;
      padding:12px 14px;
      min-width: 140px;
    }
    .stat .n{font-weight:800}
    .stat .l{font-size:12px; color:var(--muted)}

    /* Services */
    .services-grid{
      grid-template-columns: repeat(3, 1fr);
    }
    @media (max-width: 920px){ .services-grid{grid-template-columns:1fr} }
    .service{padding:18px}
    .service .tag{
      font-size:12px; color:var(--muted);
      display:inline-block;
      padding:7px 10px;
      border-radius:999px;
      border:1px solid var(--line);
      background: rgba(251,247,242,0.8);
      margin-bottom:10px;
    }
    .service h3{margin:10px 0 8px; font-size:18px}
    .price-row{display:flex; justify-content:space-between; gap:10px; margin-top:12px; padding-top:12px; border-top:1px dashed var(--line)}
    .price-row b{font-weight:800}

    /* Gallery */
    .gallery{
      grid-template-columns: repeat(12, 1fr);
    }
    .ph{
      border-radius: 16px;
      border:1px solid var(--line);
      background:
        linear-gradient(180deg, rgba(255,255,255,0.85), rgba(255,255,255,0.45)),
        radial-gradient(circle at 30% 30%, rgba(232,220,207,0.9) 0%, rgba(214,195,179,0.35) 55%, rgba(255,255,255,0) 70%);
      min-height: 140px;
      box-shadow: 0 10px 22px rgba(0,0,0,0.06);
    }
    .gallery .ph:nth-child(1){grid-column: span 5; min-height: 220px}
    .gallery .ph:nth-child(2){grid-column: span 7; min-height: 220px}
    .gallery .ph:nth-child(3){grid-column: span 4}
    .gallery .ph:nth-child(4){grid-column: span 4}
    .gallery .ph:nth-child(5){grid-column: span 4}
    @media (max-width: 920px){
      .gallery{grid-template-columns:1fr}
      .gallery .ph{grid-column:auto !important}
    }

    /* Booking */
    .booking-wrap{
      display:grid;
      grid-template-columns: 1.05fr 0.95fr;
      gap:18px;
      align-items:start;
    }
    @media (max-width: 920px){ .booking-wrap{grid-template-columns:1fr} }
    form{padding:18px}
    .fields{display:grid; grid-template-columns:1fr 1fr; gap:12px}
    @media (max-width: 620px){ .fields{grid-template-columns:1fr} }
    label{display:block; font-size:13px; color:var(--muted); margin:2px 0 6px}
    input, select, textarea{
      width:100%;
      padding:12px 12px;
      border-radius: 14px;
      border:1px solid var(--line);
      background: rgba(255,255,255,0.9);
      outline:none;
      font: inherit;
    }
    textarea{min-height: 110px; resize: vertical}
    input:focus, select:focus, textarea:focus{
      border-color: rgba(31,31,31,0.25);
      box-shadow: 0 0 0 4px rgba(232,220,207,0.65);
    }
    .form-actions{display:flex; gap:10px; flex-wrap:wrap; margin-top:14px}
    .note{
      padding:18px;
    }
    .note ul{margin:10px 0 0; padding-left:18px; color:var(--muted); line-height:1.7}

    /* Footer */
    footer{
      padding:26px 0 34px;
      border-top:1px solid var(--line);
      background: rgba(251,247,242,0.55);
    }
    .footer-grid{
      display:grid;
      grid-template-columns: 1.2fr 1fr 1fr;
      gap:18px;
    }
    @media (max-width: 920px){ .footer-grid{grid-template-columns:1fr} }
    .badge{
      display:inline-flex; align-items:center; gap:10px;
      padding:10px 12px;
      border-radius: 14px;
      border:1px solid var(--line);
      background: rgba(255,255,255,0.75);
      margin-top:12px;
      color:var(--muted);
      font-size:13px;
    }
  </style>
</head>

<body>
  <header>
    <div class="container">
      <div class="nav">
        <a class="brand" href="#top" aria-label="Home">
          <span class="logo" aria-hidden="true"></span>
          <span>Beige Beauty Studio</span>
        </a>

        <nav class="navlinks" aria-label="Primary">
          <a href="#services">Services</a>
          <a href="#gallery">Gallery</a>
          <a href="#about">About</a>
          <a href="#reviews">Reviews</a>
          <a href="#book">Book</a>
          <a href="#contact">Contact</a>
        </nav>

        <div class="nav-cta">
          <a class="btn ghost" href="#book">Availability</a>
          <a class="btn primary" href="#book">Book Now</a>
          <button class="btn burger" id="burger" type="button" aria-expanded="false" aria-controls="mobileMenu">
            Menu
          </button>
        </div>
      </div>

      <div class="mobile" id="mobileMenu" aria-label="Mobile Menu">
        <a href="#services">Services</a>
        <a href="#gallery">Gallery</a>
        <a href="#about">About</a>
        <a href="#reviews">Reviews</a>
        <a href="#book">Book</a>
        <a href="#contact">Contact</a>
        <div class="row">
          <a class="btn primary" href="#book" style="flex:1">Book Now</a>
          <a class="btn" href="#contact" style="flex:1">Call / Text</a>
        </div>
      </div>
    </div>
  </header>

  <main id="top">
    <!-- HERO -->
    <section class="hero">
      <div class="container">
        <div class="hero-wrap">
          <div class="card hero-left">
            <div class="pill">✨ Luxury beauty • Beige & white aesthetic • Online booking</div>
            <h1 class="h1">Soft glam, flawless results — book in minutes.</h1>
            <p class="p">
              Beige Beauty Studio offers lashes, brows, facials, waxing and makeup in a calm,
              minimalist space. Choose a service, pick a time, and you’re locked in.
            </p>

            <div class="actions">
              <a class="btn primary" href="#book">Book an Appointment</a>
              <a class="btn" href="#services">View Services</a>
              <a class="btn" href="#contact">Location & Hours</a>
            </div>

            <div class="stats">
              <div class="stat">
                <div class="n">4.9★</div>
                <div class="l">Client rating</div>
              </div>
              <div class="stat">
                <div class="n">Same-week</div>
                <div class="l">Availability</div>
              </div>
              <div class="stat">
                <div class="n">Studio</div>
                <div class="l">Beige + white</div>
              </div>
            </div>

            <p class="small" style="margin-top:14px">
              Tip: Replace the salon name, phone, and address in the footer + contact section.
            </p>
          </div>

          <div class="hero-right" aria-label="Salon preview panel">
            <div class="hero-tiles">
              <div class="tile">
                <b>Signature Set</b>
                <span>Lashes + brow tidy. Soft, lifted, and natural.</span>
              </div>
              <div class="tile">
                <b>Glow Facial</b>
                <span>Hydration, exfoliation, and dewy skin finish.</span>
              </div>
              <div class="tile">
                <b>Online Booking</b>
                <span>Choose your time + request extras instantly.</span>
              </div>
              <div class="tile">
                <b>Aftercare</b>
                <span>Simple routines so results last longer.</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SERVICES -->
    <section class="section" id="services">
      <div class="container">
        <h2 class="h2">Services & pricing</h2>
        <p class="p" style="margin-bottom:16px">
          Edit these to match your menu. Prices are examples.
        </p>

        <div class="grid services-grid">
          <div class="card service">
            <div class="tag">Lashes</div>
            <h3>Classic Lash Set</h3>
            <p class="p">Natural, everyday definition. Great for first-timers.</p>
            <div class="price-row"><span>75 min</span><b>$120</b></div>
          </div>

          <div class="card service">
            <div class="tag">Brows</div>
            <h3>Brow Shape + Tint</h3>
            <p class="p">Clean shape + soft tint for fuller-looking brows.</p>
            <div class="price-row"><span>40 min</span><b>$65</b></div>
          </div>

          <div class="card service">
            <div class="tag">Skin</div>
            <h3>Signature Glow Facial</h3>
            <p class="p">Exfoliate, hydrate, and glow — perfect pre-event.</p>
            <div class="price-row"><span>60 min</span><b>$110</b></div>
          </div>

          <div class="card service">
            <div class="tag">Waxing</div>
            <h3>Brazilian Wax</h3>
            <p class="p">Smooth results with gentle technique and aftercare.</p>
            <div class="price-row"><span>30 min</span><b>$60</b></div>
          </div>

          <div class="card service">
            <div class="tag">Makeup</div>
            <h3>Soft Glam Makeup</h3>
            <p class="p">Bridal, event or photos. Luminous, long-wear finish.</p>
            <div class="price-row"><span>75 min</span><b>$140</b></div>
          </div>

          <div class="card service">
            <div class="tag">Packages</div>
            <h3>Beauty Refresh</h3>
            <p class="p">Brows + lip wax + mini facial. Quick reset.</p>
            <div class="price-row"><span>60 min</span><b>$95</b></div>
          </div>
        </div>
      </div>
    </section>

    <!-- GALLERY -->
    <section class="section" id="gallery">
      <div class="container">
        <h2 class="h2">Gallery</h2>
        <p class="p" style="margin-bottom:16px">
          Replace these placeholders with your photos.
        </p>

        <div class="grid gallery">
          <div class="ph" title="Placeholder image"></div>
          <div class="ph" title="Placeholder image"></div>
          <div class="ph" title="Placeholder image"></div>
          <div class="ph" title="Placeholder image"></div>
          <div class="ph" title="Placeholder image"></div>
        </div>
      </div>
    </section>

    <!-- ABOUT + REVIEWS -->
    <section class="section" id="about">
      <div class="container">
        <div class="grid" style="grid-template-columns: 1fr 1fr; gap:18px">
          <div class="card" style="padding:18px">
            <h2 class="h2">About the studio</h2>
            <p class="p">
              Beige Beauty Studio is all about clean, elevated beauty. We focus on precision, comfort,
              and results that look expensive — without the heavy feel.
            </p>
            <div class="badge">📍 Add your suburb + city here</div>
            <div class="badge">🕒 Open Tue–Sat • Late nights Thu</div>
          </div>

          <div class="card" style="padding:18px" id="reviews">
            <h2 class="h2">Client love</h2>
            <p class="p">“Obsessed. The lashes look so natural and last ages.”</p>
            <p class="small">— Olivia</p>
            <hr style="border:none;border-top:1px solid var(--line); margin:14px 0">
            <p class="p">“The studio is stunning and the facial was unreal.”</p>
            <p class="small">— Mia</p>
            <hr style="border:none;border-top:1px solid var(--line); margin:14px 0">
            <p class="p">“Brows are PERFECT every single time.”</p>
            <p class="small">— Chloe</p>
          </div>
        </div>
      </div>
    </section>

    <!-- BOOKING -->
    <section class="section" id="book">
      <div class="container">
        <h2 class="h2">Book online</h2>
        <p class="p" style="margin-bottom:16px">
          Fill this out and we’ll confirm your time. (You can switch this to Calendly/SimplyBook below.)
        </p>

        <div class="booking-wrap">
          <div class="card">
            <!-- OPTION A: Formspree email form (recommended for easy setup)
                 1) Go to https://formspree.io/ and create a form
                 2) Replace the action URL with yours
            -->
            <form id="bookingForm" action="https://formspree.io/f/your_form_id" method="POST">
              <div class="fields">
                <div>
                  <label for="name">Full name</label>
                  <input id="name" name="name" autocomplete="name" required placeholder="Your name" />
                </div>
                <div>
                  <label for="phone">Phone</label>
                  <input id="phone" name="phone" autocomplete="tel" required placeholder="0400 000 000" />
                </div>
                <div>
                  <label for="email">Email</label>
                  <input id="email" name="email" type="email" autocomplete="email" required placeholder="you@email.com" />
                </div>
                <div>
                  <label for="service">Service</label>
                  <select id="service" name="service" required>
                    <option value="">Select a service</option>
                    <option>Classic Lash Set</option>
                    <option>Brow Shape + Tint</option>
                    <option>Signature Glow Facial</option>
                    <option>Brazilian Wax</option>
                    <option>Soft Glam Makeup</option>
                    <option>Beauty Refresh Package</option>
                  </select>
                </div>
                <div>
                  <label for="date">Preferred date</label>
                  <input id="date" name="date" type="date" required />
                </div>
                <div>
                  <label for="time">Preferred time</label>
                  <input id="time" name="time" type="time" required />
                </div>
              </div>

              <div style="margin-top:12px">
                <label for="notes">Notes (optional)</label>
                <textarea id="notes" name="notes" placeholder="Anything we should know? e.g., sensitive skin, refill details, event date…"></textarea>
              </div>

              <input type="hidden" name="_subject" value="New Booking Request - Beige Beauty Studio" />
              <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off" />

              <div class="form-actions">
                <button class="btn primary" type="submit">Request Booking</button>
                <a class="btn" href="#contact">Questions? Contact us</a>
              </div>

              <p class="small" style="margin-top:12px">
                By submitting, you agree to our cancellation policy (24h notice).
              </p>
            </form>
          </div>

          <div class="card note">
            <h3 style="margin:0 0 8px">Want instant booking?</h3>
            <p class="p">
              Replace the form with a booking widget (Calendly / SimplyBook / Fresha).
            </p>
            <ul>
              <li><b>Calendly:</b> paste your embed code here.</li>
              <li><b>SimplyBook:</b> paste the widget snippet.</li>
              <li><b>Fresha:</b> add your “Book now” link.</li>
            </ul>

            <div style="margin-top:14px; padding:14px; border-radius:16px; border:1px dashed var(--line); background:rgba(251,247,242,0.65)">
              <div class="small"><b>Embed spot:</b> replace this box with your widget</div>
              <div class="small" style="margin-top:8px">Example:</div>
              <pre class="small" style="white-space:pre-wrap; margin:8px 0 0; background:rgba(255,255,255,0.7); padding:10px; border-radius:12px; border:1px solid var(--line)"><code>&lt;!-- Calendly embed goes here --&gt;
&lt;div class="calendly-inline-widget" data-url="YOUR_URL"&gt;&lt;/div&gt;</code></pre>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <section class="section" id="contact">
      <div class="container">
        <div class="grid" style="grid-template-columns: 1fr 1fr; gap:18px">
          <div class="card" style="padding:18px">
            <h2 class="h2">Contact</h2>
            <p class="p">📞 <b>0400 000 000</b> (call or text)</p>
            <p class="p">📩 <b>hello@beigebeautystudio.com</b></p>
            <p class="p">📍 <b>123 Example St, Your Suburb</b></p>
            <div style="margin-top:14px; display:flex; gap:10px; flex-wrap:wrap">
              <a class="btn primary" href="#book">Book Now</a>
              <a class="btn" href="https://instagram.com" target="_blank" rel="noopener">Instagram</a>
              <a class="btn" href="https://tiktok.com" target="_blank" rel="noopener">TikTok</a>
            </div>

            <hr style="border:none;border-top:1px solid var(--line); margin:16px 0">

            <h3 style="margin:0 0 8px">Hours</h3>
            <p class="p">Tue–Fri: 10am–6pm</p>
            <p class="p">Thu Late: 10am–8pm</p>
            <p class="p">Sat: 9am–2pm</p>
          </div>

          <div class="card" style="padding:18px">
            <h2 class="h2">Find us</h2>
            <p class="p" style="margin-bottom:12px">
              Swap this placeholder for a Google Maps embed.
            </p>
            <div style="border:1px solid var(--line); border-radius:16px; overflow:hidden; background:rgba(255,255,255,0.75)">
              <div style="padding:18px" class="small">
                Google Maps embed goes here.<br/>
                Tip: Search your address → “Share” → “Embed a map” → copy iframe.
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <div class="container">
      <div class="footer-grid">
        <div>
          <div style="display:flex; align-items:center; gap:10px">
            <span class="logo" aria-hidden="true"></span>
            <b>Beige Beauty Studio</b>
          </div>
          <p class="small" style="margin-top:10px">
            Minimal, luxe beauty appointments. Beige + white branding. Online booking.
          </p>
        </div>
        <div>
          <b>Quick links</b>
          <div style="display:grid; gap:8px; margin-top:10px">
            <a class="small" href="#services">Services</a>
            <a class="small" href="#book">Book</a>
            <a class="small" href="#contact">Contact</a>
          </div>
        </div>
        <div>
          <b>Policies</b>
          <div style="display:grid; gap:8px; margin-top:10px">
            <span class="small">24h cancellation policy</span>
            <span class="small">Late arrivals may be shortened</span>
            <span class="small">Deposits optional</span>
          </div>
        </div>
      </div>

      <div style="margin-top:18px; display:flex; justify-content:space-between; gap:10px; flex-wrap:wrap; border-top:1px solid var(--line); padding-top:14px">
        <span class="small">© <span id="year"></span> Beige Beauty Studio</span>
        <span class="small">Made in beige 🤍</span>
      </div>
    </div>
  </footer>

  <script>
    // Year
    document.getElementById('year').textContent = new Date().getFullYear();

    // Mobile menu toggle
    const burger = document.getElementById('burger');
    const menu = document.getElementById('mobileMenu');

    burger?.addEventListener('click', () => {
      const isOpen = menu.style.display === 'block';
      menu.style.display = isOpen ? 'none' : 'block';
      burger.setAttribute('aria-expanded', String(!isOpen));
    });

    // Optional: basic client-side confirmation (doesn't replace Formspree / backend)
    const form = document.getElementById('bookingForm');
    form?.addEventListener('submit', () => {
      // If you're using Formspree, it will handle submission.
      // This just improves UX for some browsers.
      setTimeout(() => alert("Booking request sent! We'll confirm shortly 🤍"), 350);
    });
  </script>
</body>
</html>
