# Day32
Think Like a Marketing Strategist
[think-like-a-marketing-strategist.html](https://github.com/user-attachments/files/29634733/think-like-a-marketing-strategist.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Think Like a Marketing Strategist: Grow This Brand</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.development.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.development.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.5/babel.min.js"></script>
<style>
  :root{
    --bg:#08090f;
    --panel:#111421;
    --panel2:#161a2c;
    --border:#242a42;
    --violet:#8b5cf6;
    --pink:#ec4899;
    --cyan:#22d3ee;
    --green:#22c55e;
    --orange:#f59e0b;
    --red:#ef4444;
    --text:#eef1fb;
    --muted:#8d94b3;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    font-family:'Segoe UI',system-ui,-apple-system,sans-serif;
    background:
      radial-gradient(circle at 10% 0%, rgba(139,92,246,0.14), transparent 45%),
      radial-gradient(circle at 90% 100%, rgba(236,72,153,0.10), transparent 45%),
      var(--bg);
    color:var(--text);
    min-height:100vh;
  }
  #root{max-width:980px;margin:0 auto;padding:20px 16px 60px;}

  h1,h2,h3,h4{margin:0;}
  p{line-height:1.6;}

  .top-nav{
    display:flex;justify-content:space-between;align-items:center;
    padding:14px 18px;background:linear-gradient(135deg,var(--panel),var(--panel2));
    border:1px solid var(--border);border-radius:14px;margin-bottom:20px;flex-wrap:wrap;gap:10px;
  }
  .brand-title{
    font-size:17px;font-weight:800;letter-spacing:.3px;
    background:linear-gradient(90deg,var(--violet),var(--pink));
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .brand-sub{font-size:11.5px;color:var(--muted);margin-top:2px;}

  .progress-wrap{display:flex;align-items:center;gap:6px;}
  .progress-dot{
    width:10px;height:10px;border-radius:50%;background:var(--border);transition:all .3s;
  }
  .progress-dot.active{background:linear-gradient(90deg,var(--violet),var(--pink));width:26px;border-radius:8px;}
  .progress-dot.done{background:var(--cyan);}

  .card{
    background:linear-gradient(160deg,var(--panel),var(--panel2));
    border:1px solid var(--border);border-radius:16px;padding:22px;margin-bottom:18px;
    animation:fadeUp .4s ease;
  }
  @keyframes fadeUp{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}

  .section-label{
    font-size:11px;text-transform:uppercase;letter-spacing:1px;color:var(--cyan);font-weight:700;margin-bottom:6px;
  }
  .section-title{font-size:22px;font-weight:800;margin-bottom:8px;}
  .section-desc{color:var(--muted);font-size:14px;margin-bottom:16px;}

  .info-box{
    background:rgba(139,92,246,0.08);border:1px solid rgba(139,92,246,0.25);
    border-radius:12px;padding:14px 16px;margin:14px 0;font-size:13.5px;
  }
  .info-box .label{font-weight:700;color:var(--violet);margin-bottom:4px;font-size:12px;text-transform:uppercase;letter-spacing:.5px;}
  .why-box{
    background:rgba(34,211,238,0.07);border:1px solid rgba(34,211,238,0.25);
    border-radius:12px;padding:14px 16px;margin:10px 0 14px;font-size:13.5px;
  }
  .why-box .label{font-weight:700;color:var(--cyan);margin-bottom:4px;font-size:12px;text-transform:uppercase;letter-spacing:.5px;}

  .grid{display:grid;gap:12px;}
  .grid-2{grid-template-columns:repeat(2,1fr);}
  .grid-3{grid-template-columns:repeat(3,1fr);}
  @media(max-width:700px){.grid-2,.grid-3{grid-template-columns:1fr;}}

  .option-card{
    background:var(--panel2);border:1px solid var(--border);border-radius:14px;padding:16px;
    cursor:pointer;transition:all .2s;position:relative;
  }
  .option-card:hover{border-color:var(--violet);transform:translateY(-2px);}
  .option-card.selected{border-color:var(--pink);background:rgba(236,72,153,0.08);box-shadow:0 0 0 1px var(--pink);}
  .option-card.disabled{opacity:.35;cursor:not-allowed;}
  .option-emoji{font-size:26px;margin-bottom:8px;}
  .option-title{font-weight:700;font-size:14.5px;margin-bottom:4px;}
  .option-desc{font-size:12.5px;color:var(--muted);}
  .check-badge{
    position:absolute;top:10px;right:10px;background:var(--pink);color:#fff;font-size:11px;
    border-radius:20px;padding:2px 8px;font-weight:700;
  }

  button{font-family:inherit;}
  .btn{
    background:var(--panel2);border:1px solid var(--border);color:var(--text);
    padding:11px 18px;border-radius:10px;cursor:pointer;font-size:13.5px;font-weight:600;
    transition:all .15s;
  }
  .btn:hover{border-color:var(--cyan);color:var(--cyan);}
  .btn:disabled{opacity:.4;cursor:not-allowed;}
  .btn-primary{
    background:linear-gradient(90deg,var(--violet),var(--pink));border:none;color:#fff;
  }
  .btn-primary:hover{transform:translateY(-1px);color:#fff;filter:brightness(1.08);}
  .btn-secondary{background:transparent;border:1px solid var(--border);}
  .btn-row{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-top:18px;flex-wrap:wrap;}

  input[type=text], textarea, select{
    width:100%;background:#0b0e18;border:1px solid var(--border);color:var(--text);
    padding:10px 12px;border-radius:10px;font-size:13.5px;font-family:inherit;
  }
  input[type=text]:focus, textarea:focus{outline:none;border-color:var(--violet);}
  label.field-label{font-size:12.5px;color:var(--muted);font-weight:600;display:block;margin:10px 0 5px;}

  .tag{
    display:inline-block;background:var(--panel2);border:1px solid var(--border);
    border-radius:20px;padding:4px 12px;font-size:12px;margin:2px 4px 2px 0;color:var(--muted);
  }
  .tag.strong{border-color:var(--violet);color:var(--violet);}

  .ask-claude-card{
    background:linear-gradient(135deg, rgba(139,92,246,0.10), rgba(34,211,238,0.06));
    border:1px dashed rgba(139,92,246,0.5);border-radius:14px;padding:16px;margin-top:16px;
  }
  .ask-claude-card .ac-title{
    font-weight:700;font-size:13px;color:var(--violet);margin-bottom:8px;
    display:flex;align-items:center;gap:6px;
  }
  .ac-prompt{
    background:#0b0e18;border:1px solid var(--border);border-radius:10px;padding:12px;
    font-family:'Consolas',monospace;font-size:12.5px;color:#c7d2fe;white-space:pre-wrap;line-height:1.5;
  }
  .copy-btn{
    margin-top:8px;font-size:11.5px;padding:6px 12px;
  }

  .week-card{
    border-left:3px solid var(--violet);background:var(--panel2);border-radius:10px;
    padding:14px 16px;margin-bottom:10px;
  }
  .week-card h4{font-size:14px;color:var(--cyan);margin-bottom:4px;}
  .week-card p{font-size:13px;color:var(--muted);margin:4px 0;}

  .event-box{
    background:rgba(245,158,11,0.08);border:1px solid rgba(245,158,11,0.35);
    border-radius:14px;padding:18px;margin-bottom:16px;
  }
  .event-box .event-title{font-weight:800;font-size:16px;color:var(--orange);margin-bottom:6px;}

  .report-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
  @media(max-width:700px){.report-grid{grid-template-columns:1fr;}}
  .report-item{
    background:var(--panel2);border:1px solid var(--border);border-radius:12px;padding:14px 16px;
  }
  .report-item .ri-title{font-size:12px;text-transform:uppercase;letter-spacing:.5px;color:var(--pink);font-weight:700;margin-bottom:6px;}
  .report-item p{font-size:13px;color:var(--text);margin:0;}

  .lesson-item{
    display:flex;gap:10px;align-items:flex-start;background:var(--panel2);
    border:1px solid var(--border);border-radius:10px;padding:12px 14px;margin-bottom:8px;
  }
  .lesson-num{
    background:linear-gradient(90deg,var(--violet),var(--pink));color:#fff;font-weight:800;
    width:24px;height:24px;border-radius:50%;display:flex;align-items:center;justify-content:center;
    font-size:12px;flex-shrink:0;
  }

  .pillar-badge{
    display:inline-flex;align-items:center;gap:6px;background:rgba(139,92,246,0.15);
    border:1px solid var(--violet);color:#d8c7ff;padding:5px 12px;border-radius:20px;font-size:12.5px;margin:3px 4px 3px 0;
  }

  .fine-print{font-size:11.5px;color:var(--muted);margin-top:10px;font-style:italic;}

  ::-webkit-scrollbar{width:8px;}
  ::-webkit-scrollbar-thumb{background:var(--border);border-radius:10px;}
</style>
</head>
<body>
<div id="root"></div>

<script type="text/babel">
const { useState } = React;

/* =========================================================
   DATA LIBRARIES
========================================================= */

const INDUSTRIES = [
  {industry:"Specialty Coffee Roaster", audience:"Urban millennials who care about ethical sourcing and craft quality", budget:"$1,500/month", challenge:"Struggling to stand out against big coffee chains despite better quality", competitors:["BrewCraft Co.", "Origin Beans", "The Roast House"]},
  {industry:"Sustainable Sneaker Brand", audience:"Gen Z eco-conscious shoppers aged 18-27", budget:"$3,000/month", challenge:"High product interest online but low conversion to actual purchases", competitors:["Terra Step", "EcoStride", "GreenSole"]},
  {industry:"Boutique Fitness Studio", audience:"Busy professionals aged 28-45 seeking convenient, community-driven workouts", budget:"$800/month", challenge:"Member churn after the first month; hard to build loyalty", competitors:["FlexFit Gym", "CorePower Studios", "UrbanSweat"]},
  {industry:"Plant-Based Meal Kit Service", audience:"Health-focused families and young professionals with little cooking time", budget:"$5,000/month", challenge:"Customer acquisition cost is too high relative to lifetime value", competitors:["GreenPlate", "VeggieBox", "PureHarvest Kits"]},
  {industry:"Indie Mobile Game Studio", audience:"Casual gamers aged 16-34 who enjoy puzzle and story-driven games", budget:"$1,200/month", challenge:"Great reviews but almost no organic discovery in a crowded app store", competitors:["PixelForge Studio", "Nightlight Games", "LoopBit"]},
  {industry:"Handmade Skincare Line", audience:"Women aged 25-40 interested in clean beauty and self-care rituals", budget:"$2,000/month", challenge:"Strong repeat customers but very slow new customer growth", competitors:["Petal & Clay", "Bare Ritual", "Glow Apothecary"]},
  {industry:"B2B Project Management SaaS", audience:"Operations managers at mid-sized companies (50-500 employees)", budget:"$8,000/month", challenge:"Long sales cycles and low brand awareness compared to established players", competitors:["FlowStack", "TaskGrid", "OpsPilot"]},
  {industry:"Local Farm-to-Table Restaurant", audience:"Foodies and families in a mid-sized city who value fresh, local ingredients", budget:"$600/month", challenge:"Great in-person experience but almost no online visibility", competitors:["Harvest Table", "The Copper Fork", "Field & Flame"]},
  {industry:"Kids' Educational Subscription Box", audience:"Parents of children aged 5-10 who want screen-free learning activities", budget:"$2,500/month", challenge:"Parents love the product after trying it, but trial signups are low", competitors:["CurioBox", "LittleLearners Co.", "BrightMinds Kit"]},
  {industry:"Direct-to-Consumer Pet Food Brand", audience:"Millennial pet owners who treat pets like family and want premium nutrition", budget:"$4,000/month", challenge:"High shipping costs make pricing hard to justify against grocery store brands", competitors:["Wholesome Bowl", "PetNourish", "Farmhouse Pet Co."]}
];

const PLATFORMS_BUSINESS = [
  {name:"Instagram", emoji:"📸", good:"Great for visually appealing products, lifestyle storytelling, and reaching younger, engaged audiences through Reels and Stories.", bad:"Less effective for highly technical B2B products where buyers research via search or peer reviews instead."},
  {name:"TikTok", emoji:"🎵", good:"Unmatched reach for organic discovery, especially with younger audiences and products that photograph or demo well in short video.", bad:"Not ideal for slow-consideration purchases like enterprise software, where trust and detail matter more than virality."},
  {name:"LinkedIn", emoji:"💼", good:"The best channel for B2B products, thought leadership, and reaching decision-makers by job title and industry.", bad:"Weak for impulse-buy consumer products aimed at a general or younger audience."},
  {name:"Facebook", emoji:"📘", good:"Strong for community building, local business visibility, and reaching an older, high-purchasing-power demographic.", bad:"Organic reach is very limited without paid spend, and younger audiences are largely absent."},
  {name:"Pinterest", emoji:"📌", good:"Excellent for products tied to inspiration and planning — home, food, fashion, weddings — with a long content shelf life.", bad:"Poor fit for services, software, or anything that isn't visually 'save-worthy'."},
  {name:"YouTube", emoji:"▶️", good:"Best for in-depth education, product demos, and building long-term trust through searchable evergreen content.", bad:"Requires more production effort and a longer runway before results show, which can strain a small budget."},
  {name:"X / Twitter", emoji:"🐦", good:"Useful for real-time engagement, industry conversations, and building credibility in tech, media, or fast-moving niches.", bad:"Lower purchase intent overall, and the algorithm favors frequent posting which can be hard to sustain."},
  {name:"Email Newsletter", emoji:"✉️", good:"Owned audience with the highest ROI of any channel — you're not at the mercy of an algorithm.", bad:"Takes longer to grow a list, and it doesn't help with new audience discovery on its own."}
];

const PLATFORMS_PERSONAL = [
  {name:"LinkedIn", emoji:"💼", good:"The strongest platform for personal brands built around expertise — ideal for career advice, industry insight, and professional storytelling.", bad:"Less suited for personal brands centered on entertainment, lifestyle, or highly visual creative work."},
  {name:"X / Twitter", emoji:"🐦", good:"Great for building an audience of peers in real time, sharing hot takes, and getting discovered through conversations and quote-shares.", bad:"Requires frequent, consistent posting to stay visible, which can be hard without a system."},
  {name:"YouTube", emoji:"▶️", good:"The best channel for demonstrating deep expertise over time and building a searchable library people trust.", bad:"High production effort relative to other platforms, and growth is usually slower at first."},
  {name:"Newsletter", emoji:"✉️", good:"Builds a direct, owned relationship with your audience that no algorithm can take away — ideal for long-term personal brand equity.", bad:"Doesn't help much with new audience discovery; needs another channel feeding it."},
  {name:"Instagram", emoji:"📸", good:"Good for humanizing a personal brand through behind-the-scenes content and everyday storytelling.", bad:"Less effective if your niche is idea-driven rather than visual or lifestyle-driven."},
  {name:"TikTok", emoji:"🎵", good:"Fastest path to discovery and follower growth if you're comfortable on camera and can simplify ideas quickly.", bad:"Skews younger and more entertainment-driven, which may not fit a strictly professional niche."},
  {name:"Facebook", emoji:"📘", good:"Useful for community-building through groups, especially for niches with an older audience.", bad:"Rarely the primary platform for building an individual's public personal brand."},
  {name:"Pinterest", emoji:"📌", good:"Works only if your personal brand centers on highly visual, planning-oriented content.", bad:"Weak fit for most thought-leadership or advice-based personal brands."}
];

const PILLARS_BUSINESS = [
  {name:"Product Education", desc:"Content that teaches people how to use or benefit from the product.", goal:"Builds trust and reduces purchase hesitation."},
  {name:"Behind the Scenes", desc:"Showing how the product is made or how the team works.", goal:"Builds authenticity and emotional connection."},
  {name:"Customer Stories", desc:"Testimonials, reviews, and real customer transformations.", goal:"Provides social proof that drives conversion."},
  {name:"Brand Values & Mission", desc:"Content about what the brand stands for and why it exists.", goal:"Attracts values-aligned customers and builds loyalty."},
  {name:"Trend & Culture Commentary", desc:"Reacting to trends, news, or culture relevant to the audience.", goal:"Keeps the brand feeling current and boosts discoverability."},
  {name:"Promotions & Offers", desc:"Sales, discounts, and limited-time campaigns.", goal:"Drives short-term revenue and urgency."},
  {name:"User-Generated Content", desc:"Reposting or highlighting content created by customers.", goal:"Builds community and lowers content production cost."},
  {name:"Founder / Team Spotlight", desc:"Putting a human face behind the brand.", goal:"Builds trust through relatability, especially for small brands."}
];

const PILLARS_PERSONAL = [
  {name:"Thought Leadership", desc:"Sharing your unique point of view, frameworks, or predictions in your niche.", goal:"Builds authority and gets you known for a specific idea."},
  {name:"Personal Story", desc:"Sharing your journey, struggles, and turning points.", goal:"Builds emotional connection and relatability."},
  {name:"Behind the Scenes", desc:"Showing your process, routines, and how you actually work.", goal:"Builds trust through transparency."},
  {name:"Audience Education", desc:"Teaching practical, tactical lessons your audience can use immediately.", goal:"Builds authority and gives people a reason to follow consistently."},
  {name:"Community Engagement", desc:"Responding to comments, starting conversations, amplifying others.", goal:"Builds relationships that drive word-of-mouth growth."},
  {name:"Wins & Milestones", desc:"Sharing progress, achievements, and lessons from them.", goal:"Builds momentum and social proof over time."},
  {name:"Contrarian Takes", desc:"Respectfully challenging common assumptions in your niche.", goal:"Sparks engagement and differentiates your voice."},
  {name:"Q&A / Audience Requests", desc:"Directly answering questions your audience is asking.", goal:"Builds a two-way relationship and shows you're listening."}
];

const EVENTS_BUSINESS = [
  {title:"🚀 A Post Goes Viral", desc:"One of your posts unexpectedly gets 50x your normal reach overnight.", options:[
    {label:"Immediately post a follow-up capitalizing on the momentum", outcome:"Smart move — you rode the wave and converted attention into a bigger audience before it faded.", tag:"good"},
    {label:"Do nothing and let it run its course", outcome:"A missed opportunity — most viral moments fade within 48 hours, and you didn't capture the extra attention.", tag:"bad"}
  ]},
  {title:"⚠️ A Competitor Launches a Copycat Campaign", desc:"A direct competitor releases a campaign that looks strikingly similar to yours.", options:[
    {label:"Publicly call them out for copying", outcome:"Risky — it drew attention but made your brand look reactive and small rather than confident.", tag:"bad"},
    {label:"Stay focused and double down on what makes you original", outcome:"Strong move — audiences reward consistency and originality over public feuds.", tag:"good"}
  ]},
  {title:"💥 A Product Issue Goes Public", desc:"A customer complaint about a product flaw starts gaining traction online.", options:[
    {label:"Respond quickly, transparently, and offer a fix", outcome:"Excellent crisis management — transparency during issues usually builds more trust than it destroys.", tag:"good"},
    {label:"Delete the comments and hope it blows over", outcome:"Poor move — this usually escalates the issue and damages long-term trust.", tag:"bad"}
  ]},
  {title:"🎤 A Podcast Invitation Arrives", desc:"A mid-sized podcast in your industry invites your brand for a feature interview.", options:[
    {label:"Accept and prepare a clear, story-driven pitch", outcome:"Great move — earned media like this builds credibility that ads can't buy.", tag:"good"},
    {label:"Decline because it feels like too much effort right now", outcome:"A missed opportunity for low-cost, high-trust exposure to a new audience.", tag:"bad"}
  ]},
  {title:"📉 A Sudden Algorithm Change Tanks Reach", desc:"A platform update causes your organic reach to drop by 40% overnight.", options:[
    {label:"Diversify into another platform and lean on email/owned audience", outcome:"Wise move — reduces future risk by not depending on one algorithm.", tag:"good"},
    {label:"Panic and increase posting frequency on the same platform", outcome:"Short-term thinking — it added noise without addressing the underlying risk.", tag:"bad"}
  ]}
];

const EVENTS_PERSONAL = [
  {title:"🚀 A Post Goes Viral", desc:"One of your posts unexpectedly reaches a massive new audience overnight.", options:[
    {label:"Post a thoughtful follow-up and optimize your bio for new visitors", outcome:"Smart — you turned a moment of attention into lasting followers by making it easy for them to learn more about you.", tag:"good"},
    {label:"Ignore it and post your regularly scheduled content", outcome:"A missed opportunity — new visitors who don't find more context often don't come back.", tag:"bad"}
  ]},
  {title:"🎙️ A Podcast Invite Arrives", desc:"A podcast in your niche invites you on as a guest.", options:[
    {label:"Accept and prepare 2-3 clear, story-driven talking points", outcome:"Excellent — this builds third-party credibility that's hard to get from posting alone.", tag:"good"},
    {label:"Decline, thinking you're not 'big enough' yet", outcome:"A missed chance — audiences often connect more with authentic, in-progress stories than polished experts.", tag:"bad"}
  ]},
  {title:"😬 Someone Copies Your Content", desc:"You notice another creator closely copying your ideas and even your phrasing.", options:[
    {label:"Keep creating and let your original voice speak for itself", outcome:"Mature and effective — consistency and originality compound over time in ways copying can't replicate.", tag:"good"},
    {label:"Publicly call them out", outcome:"Risky — it can create drama that distracts from your actual message and niche.", tag:"bad"}
  ]},
  {title:"🔥 A Public Disagreement Breaks Out", desc:"You post an opinion and a well-known figure in your niche publicly disagrees with you.", options:[
    {label:"Respond respectfully and clarify your reasoning", outcome:"Strong move — disagreeing in good faith often boosts credibility and reach without damaging trust.", tag:"good"},
    {label:"Delete the post to avoid conflict", outcome:"Weak move — it can look like you don't stand behind your own point of view.", tag:"bad"}
  ]},
  {title:"📈 A Sudden Follower Spike", desc:"You gain thousands of new followers in a single day after being shared by a bigger account.", options:[
    {label:"Post a 'welcome' piece that clearly explains your niche and POV", outcome:"Great move — it converts curious new followers into people who understand exactly why to stick around.", tag:"good"},
    {label:"Assume they already know your content and change nothing", outcome:"A missed opportunity — many new followers unfollow quickly if they don't quickly understand your value.", tag:"bad"}
  ]}
];

const rand = (arr) => arr[Math.floor(Math.random()*arr.length)];

/* =========================================================
   REUSABLE COMPONENTS
========================================================= */

function ProgressBar({ step, total }) {
  return (
    <div className="progress-wrap">
      {Array.from({length: total}).map((_, i) => (
        <div key={i} className={"progress-dot " + (i === step ? "active" : i < step ? "done" : "")}></div>
      ))}
    </div>
  );
}

function AskClaudeCard({ title, prompt }) {
  const [copied, setCopied] = useState(false);
  const handleCopy = () => {
    const ta = document.createElement("textarea");
    ta.value = prompt;
    document.body.appendChild(ta);
    ta.select();
    try { document.execCommand("copy"); } catch(e) {}
    document.body.removeChild(ta);
    setCopied(true);
    setTimeout(()=>setCopied(false), 1800);
  };
  return (
    <div className="ask-claude-card">
      <div className="ac-title">🤖 How to ask Claude: {title}</div>
      <div className="ac-prompt">{prompt}</div>
      <button className="btn copy-btn" onClick={handleCopy}>{copied ? "✅ Copied!" : "📋 Copy Prompt"}</button>
    </div>
  );
}

function WhyBox({ children }) {
  return (
    <div className="why-box">
      <div className="label">Why this matters</div>
      <div>{children}</div>
    </div>
  );
}

function InfoBox({ label, children }) {
  return (
    <div className="info-box">
      <div className="label">{label}</div>
      <div>{children}</div>
    </div>
  );
}

/* =========================================================
   STEP 0: WELCOME
========================================================= */

function Welcome({ onNext }) {
  return (
    <div className="card">
      <div className="section-label">Welcome</div>
      <div className="section-title">Think Like a Marketing Strategist</div>
      <p className="section-desc">
        Most people think marketing means "make a nice-looking post." Real marketing strategy means understanding
        <b> who you're talking to, where they already pay attention, and what story earns their trust</b> — before you ever write a caption.
      </p>
      <InfoBox label="What is this?">
        This is an interactive simulation. You'll take on the role of a marketing strategist, make real strategic decisions,
        and get a Growth Report at the end showing how you did — just like a strategist would present to a client.
      </InfoBox>
      <WhyBox>
        Marketers who understand strategy first — audience, platform fit, and consistent messaging — build brands that last.
        Marketers who skip straight to "posting content" usually burn effort with little to show for it.
      </WhyBox>
      <div className="btn-row">
        <div></div>
        <button className="btn btn-primary" onClick={onNext}>Get Started →</button>
      </div>
    </div>
  );
}

/* =========================================================
   STEP 1: MODE SELECT
========================================================= */

function ModeSelect({ onSelect }) {
  const modes = [
    {id:"business", emoji:"🏢", title:"Use My Own Business", desc:"Enter details about a real or hypothetical business you want to grow."},
    {id:"personal", emoji:"🙋", title:"Build My Personal Brand", desc:"No business? Use your own name, expertise, and story as the brand."},
    {id:"random", emoji:"🎲", title:"A New Client Has Arrived", desc:"We'll randomly generate a business — industry, audience, budget, competitors, and challenge."}
  ];
  return (
    <div className="card">
      <div className="section-label">Step 1 of 6</div>
      <div className="section-title">Choose Your Path</div>
      <p className="section-desc">Every strategist starts with a brief. Choose how you want yours.</p>
      <div className="grid grid-3">
        {modes.map(m => (
          <div key={m.id} className="option-card" onClick={()=>onSelect(m.id)}>
            <div className="option-emoji">{m.emoji}</div>
            <div className="option-title">{m.title}</div>
            <div className="option-desc">{m.desc}</div>
          </div>
        ))}
      </div>
    </div>
  );
}

/* =========================================================
   STEP 1B: BRAND SETUP (business form / personal form / random)
========================================================= */

function BrandSetup({ mode, onComplete }) {
  const [bizName, setBizName] = useState("");
  const [bizIndustry, setBizIndustry] = useState("");
  const [bizAudience, setBizAudience] = useState("");
  const [bizChallenge, setBizChallenge] = useState("");

  const [personName, setPersonName] = useState("");
  const [personNiche, setPersonNiche] = useState("");
  const [personStory, setPersonStory] = useState("");

  const [randomBrand] = useState(()=> {
    const base = rand(INDUSTRIES);
    return { ...base, name: "Client #" + Math.floor(1000+Math.random()*9000) };
  });

  if (mode === "business") {
    const canContinue = bizName.trim() && bizIndustry.trim() && bizAudience.trim();
    return (
      <div className="card">
        <div className="section-label">Step 1 of 6 — Your Business</div>
        <div className="section-title">🏢 Tell Us About Your Business</div>
        <p className="section-desc">Fill in as much as you know. This becomes the brief we'll strategize around.</p>
        <label className="field-label">Business Name</label>
        <input type="text" value={bizName} onChange={e=>setBizName(e.target.value)} placeholder="e.g. Northstar Coffee Co." />
        <label className="field-label">Industry / What You Sell</label>
        <input type="text" value={bizIndustry} onChange={e=>setBizIndustry(e.target.value)} placeholder="e.g. Specialty coffee subscriptions" />
        <label className="field-label">Target Audience</label>
        <input type="text" value={bizAudience} onChange={e=>setBizAudience(e.target.value)} placeholder="e.g. Young professionals who care about quality and ethics" />
        <label className="field-label">Biggest Marketing Challenge</label>
        <textarea rows="2" value={bizChallenge} onChange={e=>setBizChallenge(e.target.value)} placeholder="e.g. People love the product once they try it, but discovery is hard"></textarea>
        <AskClaudeCard
          title="Defining your business brief"
          prompt={"I run a business called \"" + (bizName || "[Business Name]") + "\" in the " + (bizIndustry || "[industry]") + " space. My target audience is " + (bizAudience || "[describe audience]") + ". My biggest marketing challenge right now is: " + (bizChallenge || "[describe challenge]") + ". Help me clarify my positioning in 2-3 sentences before I build a marketing strategy."}
        />
        <div className="btn-row">
          <div></div>
          <button className="btn btn-primary" disabled={!canContinue} onClick={()=>onComplete({
            mode:"business",
            name: bizName, industry: bizIndustry, audience: bizAudience,
            challenge: bizChallenge || "Standing out in a crowded market with a limited budget.",
            budget: "Budget not specified — we'll assume a lean $1,000-2,000/month",
            competitors: ["Direct competitor A", "Direct competitor B", "Direct competitor C"]
          })}>Continue →</button>
        </div>
      </div>
    );
  }

  if (mode === "personal") {
    const canContinue = personName.trim() && personNiche.trim();
    return (
      <div className="card">
        <div className="section-label">Step 1 of 6 — Your Personal Brand</div>
        <div className="section-title">🙋 Tell Us About You</div>
        <p className="section-desc">Your "product" is your expertise, perspective, and story. Let's define it.</p>
        <label className="field-label">Your Name</label>
        <input type="text" value={personName} onChange={e=>setPersonName(e.target.value)} placeholder="e.g. Priya Sharma" />
        <label className="field-label">Your Niche / Area of Expertise</label>
        <input type="text" value={personNiche} onChange={e=>setPersonNiche(e.target.value)} placeholder="e.g. career growth for early-career engineers" />
        <label className="field-label">Your Story So Far (optional)</label>
        <textarea rows="2" value={personStory} onChange={e=>setPersonStory(e.target.value)} placeholder="e.g. Self-taught developer who went from bootcamp to senior engineer in 4 years"></textarea>
        <AskClaudeCard
          title="Defining your personal brand"
          prompt={"My name is " + (personName || "[Your Name]") + " and I want to build a personal brand around " + (personNiche || "[your niche]") + ". My story so far: " + (personStory || "[your story]") + ". Help me write a one-sentence positioning statement that makes clear who I help and why I'm credible."}
        />
        <div className="btn-row">
          <div></div>
          <button className="btn btn-primary" disabled={!canContinue} onClick={()=>onComplete({
            mode:"personal",
            name: personName, industry: personNiche, audience: "People earlier in their journey in " + personNiche + " who want practical, honest guidance.",
            challenge: "Standing out and being seen as credible without an existing large following.",
            budget: "Time and consistency, not ad budget",
            competitors: ["A few respected voices already established in " + personNiche]
          })}>Continue →</button>
        </div>
      </div>
    );
  }

  return (
    <div className="card">
      <div className="section-label">Step 1 of 6 — New Client Brief</div>
      <div className="section-title">🎲 A New Client Has Arrived</div>
      <p className="section-desc">Here's your randomly generated client brief. Read it carefully — this is what you're strategizing around.</p>
      <InfoBox label={randomBrand.name + " — " + randomBrand.industry}>
        <b>Audience:</b> {randomBrand.audience}<br/>
        <b>Monthly Budget:</b> {randomBrand.budget}<br/>
        <b>Competitors:</b> {randomBrand.competitors.join(", ")}<br/>
        <b>Marketing Challenge:</b> {randomBrand.challenge}
      </InfoBox>
      <WhyBox>
        Real strategists rarely get to choose their client. Working with a brief you didn't write is exactly how agency and in-house marketing jobs work.
      </WhyBox>
      <AskClaudeCard
        title="Understanding a new client brief"
        prompt={"I'm a marketing strategist working with a new client: " + randomBrand.name + ", a " + randomBrand.industry + " business. Their audience is " + randomBrand.audience + ", their monthly budget is " + randomBrand.budget + ", and their biggest challenge is: " + randomBrand.challenge + ". Help me identify the 3 most important questions I should answer before building their strategy."}
      />
      <div className="btn-row">
        <div></div>
        <button className="btn btn-primary" onClick={()=>onComplete({
          mode:"random",
          name: randomBrand.name, industry: randomBrand.industry, audience: randomBrand.audience,
          challenge: randomBrand.challenge, budget: randomBrand.budget, competitors: randomBrand.competitors
        })}>Continue →</button>
      </div>
    </div>
  );
}

/* =========================================================
   STEP 2: AUDIENCE UNDERSTANDING
========================================================= */

function AudienceUnderstanding({ brand, onNext }) {
  const isPersonal = brand.mode === "personal";
  return (
    <div className="card">
      <div className="section-label">Step 2 of 6</div>
      <div className="section-title">🎯 Understand {isPersonal ? "Your Audience" : "The Business & Audience"}</div>
      <p className="section-desc">
        Before any content or platform decision, a strategist has to deeply understand who they're speaking to and what "success" looks like.
      </p>
      <InfoBox label={isPersonal ? "Your Brand Brief" : "Business Brief"}>
        <b>{isPersonal ? "Name" : "Business"}:</b> {brand.name}<br/>
        <b>{isPersonal ? "Niche" : "Industry"}:</b> {brand.industry}<br/>
        <b>Audience:</b> {brand.audience}<br/>
        <b>{isPersonal ? "Resources" : "Budget"}:</b> {brand.budget}<br/>
        <b>{isPersonal ? "People you admire in your space" : "Competitors"}:</b> {brand.competitors.join(", ")}<br/>
        <b>Challenge:</b> {brand.challenge}
      </InfoBox>
      <WhyBox>
        Every platform choice, content idea, and piece of messaging downstream depends on getting this part right.
        A beautiful campaign aimed at the wrong audience will still fail. Audience understanding is the foundation everything else is built on.
      </WhyBox>
      <p className="section-desc" style={{marginTop:"14px"}}>
        Ask yourself: What does this audience already believe? What do they scroll past, and what makes them stop? What would make them trust {isPersonal ? "you" : "this brand"} enough to act?
      </p>
      <AskClaudeCard
        title={isPersonal ? "Understanding your audience" : "Understanding the target audience"}
        prompt={isPersonal
          ? "My personal brand is about " + brand.industry + ", and my audience is: " + brand.audience + ". Help me write 3 audience insights — what they currently believe, what content stops their scroll, and what would make them trust me enough to follow consistently."
          : "My business is " + brand.name + ", a " + brand.industry + " business. My audience is: " + brand.audience + ". Help me write 3 audience insights — what they currently believe, what content stops their scroll, and what would make them trust this brand enough to buy."
        }
      />
      <div className="btn-row">
        <div></div>
        <button className="btn btn-primary" onClick={onNext}>Continue to Platform Strategy →</button>
      </div>
    </div>
  );
}

/* =========================================================
   STEP 3: PLATFORM SELECTION
========================================================= */

function PlatformSelection({ brand, onNext }) {
  const isPersonal = brand.mode === "personal";
  const platformList = isPersonal ? PLATFORMS_PERSONAL : PLATFORMS_BUSINESS;
  const [selected, setSelected] = useState([]);

  const toggle = (name) => {
    setSelected(prev => prev.includes(name) ? prev.filter(p=>p!==name) : (prev.length < 3 ? [...prev, name] : prev));
  };

  return (
    <div className="card">
      <div className="section-label">Step 3 of 6</div>
      <div className="section-title">📱 Choose Your Platforms</div>
      <p className="section-desc">
        Pick up to <b>3 platforms</b> to focus on. More isn't always better — strategists pick platforms where the audience already spends attention.
      </p>
      <WhyBox>
        Spreading effort across every platform usually produces mediocre content everywhere.
        Focusing on 2-3 platforms that truly fit your audience produces stronger, more consistent results.
      </WhyBox>
      <div className="grid grid-2">
        {platformList.map(p => (
          <div key={p.name} className={"option-card " + (selected.includes(p.name) ? "selected" : "")} onClick={()=>toggle(p.name)}>
            {selected.includes(p.name) && <span className="check-badge">✓ Selected</span>}
            <div className="option-emoji">{p.emoji}</div>
            <div className="option-title">{p.name}</div>
            <div className="option-desc"><b style={{color:"var(--green)"}}>Why it fits:</b> {p.good}</div>
            <div className="option-desc" style={{marginTop:"6px"}}><b style={{color:"var(--red)"}}>Why it might not:</b> {p.bad}</div>
          </div>
        ))}
      </div>
      <p className="fine-print">{selected.length}/3 platforms selected.</p>
      <AskClaudeCard
        title="Evaluating platform fit"
        prompt={isPersonal
          ? "I'm building a personal brand around " + brand.industry + " as " + brand.name + ". My audience is: " + brand.audience + ". Help me evaluate whether LinkedIn, YouTube, X/Twitter, or a newsletter is the best primary platform to start with, and why."
          : "My business, " + brand.name + ", is in the " + brand.industry + " space with this audience: " + brand.audience + ". Help me evaluate which 2-3 social platforms would give the best return given a budget of " + brand.budget + "."
        }
      />
      <div className="btn-row">
        <div></div>
        <button className="btn btn-primary" disabled={selected.length===0} onClick={()=>onNext(selected)}>
          Continue to Content Pillars →
        </button>
      </div>
    </div>
  );
}

/* =========================================================
   STEP 4: CONTENT PILLARS
========================================================= */

function ContentPillars({ brand, onNext }) {
  const isPersonal = brand.mode === "personal";
  const pillarList = isPersonal ? PILLARS_PERSONAL : PILLARS_BUSINESS;
  const [selected, setSelected] = useState([]);

  const toggle = (name) => {
    setSelected(prev => prev.includes(name) ? prev.filter(p=>p!==name) : (prev.length < 3 ? [...prev, name] : prev));
  };

  return (
    <div className="card">
      <div className="section-label">Step 4 of 6</div>
      <div className="section-title">🧱 Choose Your Content Pillars</div>
      <p className="section-desc">
        Content pillars are the recurring themes that give your content strategy structure. Choose exactly <b>3</b> — trying to cover everything dilutes your message.
      </p>
      <WhyBox>
        Pillars keep content creation sustainable and strategic. Instead of asking "what do I post today?" from scratch,
        you rotate through 3 proven themes that each serve a different goal — awareness, trust, or conversion.
      </WhyBox>
      <div className="grid grid-2">
        {pillarList.map(p => (
          <div key={p.name} className={"option-card " + (selected.includes(p.name) ? "selected" : (selected.length>=3 && !selected.includes(p.name) ? "disabled" : ""))} onClick={()=>toggle(p.name)}>
            {selected.includes(p.name) && <span className="check-badge">✓ Chosen</span>}
            <div className="option-title">{p.name}</div>
            <div className="option-desc">{p.desc}</div>
            <div className="option-desc" style={{marginTop:"6px",color:"var(--cyan)"}}><b>Supports:</b> {p.goal}</div>
          </div>
        ))}
      </div>
      <p className="fine-print">{selected.length}/3 pillars chosen.</p>
      <AskClaudeCard
        title="Choosing content pillars"
        prompt={isPersonal
          ? "I'm building a personal brand as " + brand.name + " around " + brand.industry + ". Help me choose 3 content pillars from: Thought Leadership, Personal Story, Behind the Scenes, Audience Education, Community Engagement, Wins & Milestones, Contrarian Takes, Q&A — and explain which goal each one serves for someone starting out."
          : "My business " + brand.name + " sells in the " + brand.industry + " space to this audience: " + brand.audience + ". Help me choose 3 content pillars that balance brand awareness, trust-building, and conversion."
        }
      />
      <div className="btn-row">
        <div></div>
        <button className="btn btn-primary" disabled={selected.length!==3} onClick={()=>onNext(selected)}>
          Continue to 30-Day Roadmap →
        </button>
      </div>
    </div>
  );
}

/* =========================================================
   STEP 5: 30-DAY ROADMAP
========================================================= */

function Roadmap({ brand, platforms, pillars, onNext }) {
  const isPersonal = brand.mode === "personal";

  const weeks = isPersonal ? [
    {title:"Week 1: Define Your POV & Optimize Your Profile", goal:"Nail your positioning statement, rewrite your bio/headline on chosen platforms, and pin your best introductory post.", strategy:"Clarity before volume — no one follows a profile they don't understand within 5 seconds."},
    {title:"Week 2: Establish Your Pillars", goal:"Publish your first round of content across all 3 pillars: " + pillars.join(", ") + ".", strategy:"This tests which pillar resonates most before you commit further."},
    {title:"Week 3: Engage & Build Relationships", goal:"Spend equal time engaging with others in your niche as you do posting your own content.", strategy:"Personal brands grow through relationships and visibility in other people's comment sections, not posting alone."},
    {title:"Week 4: Double Down & Review", goal:"Analyze what resonated, double down on the top-performing pillar, and plan month 2.", strategy:"Strategy isn't 'set and forget' — it's a loop of publish, measure, and refine."}
  ] : [
    {title:"Week 1: Foundation & Positioning", goal:"Finalize brand voice, audience messaging, and publish an introductory campaign explaining who you are and why you exist.", strategy:"You can't convert an audience that doesn't understand you yet."},
    {title:"Week 2: Awareness Push", goal:"Focus content on the pillars that build discovery: " + pillars.slice(0,2).join(" and ") + ".", strategy:"Early weeks should prioritize being seen by the right people over selling to them."},
    {title:"Week 3: Trust & Engagement", goal:"Shift focus to trust-building content and start engaging directly with audience comments and questions.", strategy:"Trust converts browsers into buyers — this is where hesitant audiences start to lean in."},
    {title:"Week 4: Convert & Review", goal:"Introduce a clear call-to-action tied to your product, then review what content performed best.", strategy:"A strategist always closes a cycle by measuring results and using them to plan the next one."}
  ];

  return (
    <div className="card">
      <div className="section-label">Step 5 of 6</div>
      <div className="section-title">🗓️ Your 30-Day Roadmap</div>
      <p className="section-desc">
        This is a strategic roadmap, not a content calendar — it shows the <i>goal</i> of each week, not individual posts.
      </p>
      <InfoBox label="Chosen Platforms & Pillars">
        <span>Platforms: </span>{platforms.map(p=><span key={p} className="tag strong">{p}</span>)}
        <br/>
        <span>Pillars: </span>{pillars.map(p=><span key={p} className="pillar-badge">🧱 {p}</span>)}
      </InfoBox>
      {weeks.map((w,i)=>(
        <div className="week-card" key={i}>
          <h4>{w.title}</h4>
          <p><b>Goal:</b> {w.goal}</p>
          <p><b>Strategy behind it:</b> {w.strategy}</p>
        </div>
      ))}
      <WhyBox>
        Roadmaps prevent random, reactive posting. Each week builds on the last — awareness before trust, trust before conversion —
        so growth compounds instead of resetting every day.
      </WhyBox>
      <AskClaudeCard
        title="Building a 30-day roadmap"
        prompt={isPersonal
          ? "I'm building a personal brand as " + brand.name + " around " + brand.industry + ", using these content pillars: " + pillars.join(", ") + " on " + platforms.join(", ") + ". Help me build a 4-week roadmap with a clear weekly goal and strategic rationale for each week, starting with defining my POV and optimizing my profile."
          : "My business " + brand.name + " is using these content pillars: " + pillars.join(", ") + " on " + platforms.join(", ") + ". Help me build a 4-week strategic roadmap (weekly goals, not individual posts) that moves from awareness to trust to conversion."
        }
      />
      <div className="btn-row">
        <div></div>
        <button className="btn btn-primary" onClick={onNext}>Continue to the Unexpected Event →</button>
      </div>
    </div>
  );
}

/* =========================================================
   STEP 6: UNEXPECTED EVENT
========================================================= */

function UnexpectedEvent({ brand, onNext }) {
  const isPersonal = brand.mode === "personal";
  const [event] = useState(()=> rand(isPersonal ? EVENTS_PERSONAL : EVENTS_BUSINESS));
  const [choice, setChoice] = useState(null);

  return (
    <div className="card">
      <div className="section-label">Step 6 of 6</div>
      <div className="section-title">⚡ An Unexpected Event Happens</div>
      <p className="section-desc">Real strategy is tested in moments you didn't plan for. Here's what just happened:</p>
      <div className="event-box">
        <div className="event-title">{event.title}</div>
        <p>{event.desc}</p>
      </div>
      {!choice && (
        <div className="grid grid-2">
          {event.options.map((o,i)=>(
            <div key={i} className="option-card" onClick={()=>setChoice(o)}>
              <div className="option-title">{o.label}</div>
            </div>
          ))}
        </div>
      )}
      {choice && (
        <div className="info-box" style={{borderColor: choice.tag==="good" ? "rgba(34,197,94,0.4)" : "rgba(239,68,68,0.4)", background: choice.tag==="good" ? "rgba(34,197,94,0.08)" : "rgba(239,68,68,0.08)"}}>
          <div className="label" style={{color: choice.tag==="good" ? "var(--green)" : "var(--red)"}}>
            {choice.tag === "good" ? "✅ Good Call" : "⚠️ Risky Call"}
          </div>
          <div>{choice.outcome}</div>
        </div>
      )}
      <WhyBox>
        Strategists aren't judged only by their plan — they're judged by how they adapt when something unplanned happens.
        Flexibility guided by clear values (not panic) is what separates strong brands from reactive ones.
      </WhyBox>
      <AskClaudeCard
        title="Responding to an unexpected event"
        prompt={isPersonal
          ? "As a personal brand in " + brand.industry + ", this just happened: \"" + event.desc + "\" Help me think through 2 possible responses and the pros and cons of each, staying true to authenticity and consistency."
          : "My business " + brand.name + " just experienced this: \"" + event.desc + "\" Help me think through 2 possible responses and the pros and cons of each from a brand reputation and growth standpoint."
        }
      />
      <div className="btn-row">
        <div></div>
        <button className="btn btn-primary" disabled={!choice} onClick={()=>onNext(event, choice)}>
          See My Growth Report →
        </button>
      </div>
    </div>
  );
}

/* =========================================================
   FINAL: GROWTH REPORT
========================================================= */

function GrowthReport({ brand, platforms, pillars, choice, onRestart }) {
  const isPersonal = brand.mode === "personal";

  const lessonsPersonal = [
    "Authenticity beats polish — audiences follow real people with a clear point of view, not perfectly curated feeds.",
    "Consistency compounds — showing up regularly in your 3 pillars builds trust faster than occasional viral hits.",
    "Niche clarity attracts the right people — the more specific your focus, the easier it is for the right audience to find and trust you."
  ];
  const lessonsBusiness = [
    "Audience understanding comes before content — no platform or pillar choice works if you don't know who you're speaking to.",
    "Focus beats spread — 2-3 well-chosen platforms and 3 clear pillars outperform trying to be everywhere at once.",
    "Strategy is a loop, not a one-time plan — the best brands review, adapt, and refine every cycle instead of setting and forgetting."
  ];
  const lessons = isPersonal ? lessonsPersonal : lessonsBusiness;

  const bestDecision = choice.tag === "good"
    ? "Choosing \"" + choice.label + "\" in response to the unexpected event — it protected long-term trust over short-term reaction."
    : "Selecting a focused set of platforms (" + platforms.join(", ") + ") instead of trying to be everywhere at once.";

  const biggestMistake = choice.tag === "bad"
    ? "Choosing \"" + choice.label + "\" during the unexpected event — it prioritized a short-term impulse over long-term brand trust."
    : "Not yet having a clear plan for measuring which of the 3 pillars (" + pillars.join(", ") + ") actually drives results — that should be week 5's priority.";

  return (
    <div className="card">
      <div className="section-label">Final Report</div>
      <div className="section-title">📊 Growth Report — {brand.name}</div>
      <p className="section-desc">Here's your strategist debrief, summarizing every decision made throughout this simulation.</p>

      <div className="report-grid">
        <div className="report-item">
          <div className="ri-title">Audience Understanding</div>
          <p>{brand.audience}</p>
        </div>
        <div className="report-item">
          <div className="ri-title">Platform Strategy</div>
          <p>{platforms.join(", ")} — chosen for direct alignment with where this audience already spends attention.</p>
        </div>
        <div className="report-item">
          <div className="ri-title">Content Strategy</div>
          <p>Built around 3 pillars: {pillars.join(", ")} — balancing awareness, trust, and conversion.</p>
        </div>
        <div className="report-item">
          <div className="ri-title">Growth Potential</div>
          <p><b style={{color:"var(--green)"}}>High</b> — the foundation (audience clarity, focused platforms, structured pillars) is in place for compounding growth.</p>
        </div>
        <div className="report-item">
          <div className="ri-title">Best Decision</div>
          <p>{bestDecision}</p>
        </div>
        <div className="report-item">
          <div className="ri-title">Biggest Mistake / Risk</div>
          <p>{biggestMistake}</p>
        </div>
      </div>

      <h3 style={{marginTop:"22px",marginBottom:"10px",fontSize:"16px",color:"var(--cyan)"}}>Three Marketing Lessons</h3>
      {lessons.map((l,i)=>(
        <div className="lesson-item" key={i}>
          <div className="lesson-num">{i+1}</div>
          <div>{l}</div>
        </div>
      ))}

      <AskClaudeCard
        title="Turning this into a real plan"
        prompt={isPersonal
          ? "Based on this simulation, my personal brand is " + brand.name + " in " + brand.industry + ", using platforms " + platforms.join(", ") + " and content pillars " + pillars.join(", ") + ". Help me turn this into a real first-month content plan with specific post ideas for each pillar."
          : "Based on this simulation, my business " + brand.name + " is using platforms " + platforms.join(", ") + " and content pillars " + pillars.join(", ") + ". Help me turn this into a real first-month content plan with specific post ideas for each pillar."
        }
      />

      <div className="btn-row">
        <button className="btn btn-secondary" onClick={onRestart}>🔄 Start a New Simulation</button>
        <div></div>
      </div>
    </div>
  );
}

/* =========================================================
   ROOT APP
========================================================= */

function App() {
  const [step, setStep] = useState(0);
  const [mode, setMode] = useState(null);
  const [brand, setBrand] = useState(null);
  const [platforms, setPlatforms] = useState([]);
  const [pillars, setPillars] = useState([]);
  const [choiceMade, setChoiceMade] = useState(null);

  const restart = () => {
    setStep(0); setMode(null); setBrand(null); setPlatforms([]); setPillars([]);
    setChoiceMade(null);
  };

  let content = null;
  let progressIndex = 0;

  if (step === 0) {
    progressIndex = 0;
    content = <Welcome onNext={()=>setStep(1)} />;
  } else if (step === 1) {
    progressIndex = 1;
    content = <ModeSelect onSelect={(m)=>{ setMode(m); setStep(2); }} />;
  } else if (step === 2) {
    progressIndex = 1;
    content = <BrandSetup mode={mode} onComplete={(b)=>{ setBrand(b); setStep(3); }} />;
  } else if (step === 3) {
    progressIndex = 2;
    content = <AudienceUnderstanding brand={brand} onNext={()=>setStep(4)} />;
  } else if (step === 4) {
    progressIndex = 3;
    content = <PlatformSelection brand={brand} onNext={(sel)=>{ setPlatforms(sel); setStep(5); }} />;
  } else if (step === 5) {
    progressIndex = 4;
    content = <ContentPillars brand={brand} onNext={(sel)=>{ setPillars(sel); setStep(6); }} />;
  } else if (step === 6) {
    progressIndex = 5;
    content = <Roadmap brand={brand} platforms={platforms} pillars={pillars} onNext={()=>setStep(7)} />;
  } else if (step === 7) {
    progressIndex = 6;
    content = <UnexpectedEvent brand={brand} onNext={(ev,ch)=>{ setChoiceMade(ch); setStep(8); }} />;
  } else if (step === 8) {
    progressIndex = 6;
    content = <GrowthReport brand={brand} platforms={platforms} pillars={pillars} choice={choiceMade} onRestart={restart} />;
  }

  return (
    <div>
      <div className="top-nav">
        <div>
          <div className="brand-title">📈 Think Like a Marketing Strategist</div>
          <div className="brand-sub">Grow This Brand — an interactive strategy simulation</div>
        </div>
        <ProgressBar step={progressIndex} total={7} />
      </div>
      {content}
    </div>
  );
}

ReactDOM.createRoot(document.getElementById("root")).render(<App />);
</script>
</body>
</html>
https://claude.ai/public/artifacts/8b5775cd-2dd2-4ab8-ba44-82514bdb89ea<img width="624" height="18" alt="image" src="https://github.com/user-attachments/assets/1b281707-7670-4688-bd61-85277364f04d" />
