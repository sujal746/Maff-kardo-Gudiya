import React, { useState, useEffect, useRef } from 'react';

const playSound = (type) => {
  try {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (!AudioContext) return;
    const ctx = new AudioContext();
    
    if (type === 'sparkle') {
      // Shimmering star sounds
      for (let i = 0; i < 8; i++) {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'triangle';
        osc.connect(gain);
        gain.connect(ctx.destination);
        const freq = 1200 + Math.random() * 600;
        osc.frequency.setValueAtTime(freq, ctx.currentTime + i * 0.05);
        gain.gain.setValueAtTime(0.08, ctx.currentTime + i * 0.05);
        gain.gain.exponentialRampToValueAtTime(0.005, ctx.currentTime + i * 0.05 + 0.2);
        osc.start(ctx.currentTime + i * 0.05);
        osc.stop(ctx.currentTime + i * 0.05 + 0.2);
      }
    } else if (type === 'chime') {
      // Sweet harmonious chord
      const notes = [523.25, 659.25, 783.99, 1046.50]; // C5, E5, G5, C6
      notes.forEach((freq, i) => {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.frequency.setValueAtTime(freq, ctx.currentTime + i * 0.08);
        gain.gain.setValueAtTime(0.12, ctx.currentTime + i * 0.08);
        gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + i * 0.08 + 0.4);
        osc.start(ctx.currentTime + i * 0.08);
        osc.stop(ctx.currentTime + i * 0.08 + 0.4);
      });
    } else if (type === 'bounce') {
      // Playful jumpy sound
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.frequency.setValueAtTime(250, ctx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(80, ctx.currentTime + 0.25);
      gain.gain.setValueAtTime(0.15, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.25);
      osc.start();
      osc.stop(ctx.currentTime + 0.25);
    }
  } catch (e) {
    console.log('AudioContext blocked or unsupported');
  }
};

const RomanticFloaters = () => {
  const [items, setItems] = useState([]);

  useEffect(() => {
    const interval = setInterval(() => {
      setItems((prev) => [
        ...prev,
        {
          id: Date.now() + Math.random(),
          x: Math.random() * 100,
          size: Math.random() * 20 + 12,
          duration: Math.random() * 5 + 5,
          emoji: ['❤️', '💖', '🌹', '✨', '🌸', '💕'][Math.floor(Math.random() * 6)]
        },
      ]);
    }, 800);

    return () => clearInterval(interval);
  }, []);

  useEffect(() => {
    const cleanup = setInterval(() => {
      setItems((prev) => prev.filter((item) => Date.now() - item.id < 9000));
    }, 5000);
    return () => clearInterval(cleanup);
  }, []);

  return (
    <div className="fixed inset-0 pointer-events-none overflow-hidden z-0">
      {items.map((item) => (
        <span
          key={item.id}
          className="absolute select-none pointer-events-none transition-transform opacity-45"
          style={{
            left: `${item.x}%`,
            bottom: `-50px`,
            fontSize: `${item.size}px`,
            animation: `riseUp ${item.duration}s linear forwards`,
          }}
        >
          {item.emoji}
        </span>
      ))}
      <style>{`
        @keyframes riseUp {
          0% { transform: translateY(0) scale(1) rotate(0deg); opacity: 0.7; }
          100% { transform: translateY(-115vh) scale(1.8) rotate(360deg); opacity: 0; }
        }
      `}</style>
    </div>
  );
};

export default function App() {
  const [activeTab, setActiveTab] = useState('feelings');
  const [squatCount, setSquatCount] = useState(0);
  const [mood, setMood] = useState('pouty'); // angry, pouty, smile, blushing
  const [emotionsEnabled, setEmotionsEnabled] = useState(true);
  const [scratchedCoupon, setScratchedCoupon] = useState(null);
  const [noBtnPos, setNoBtnPos] = useState({ x: 0, y: 0, isMoved: false });
  const [accepted, setAccepted] = useState(false);
  const [toast, setToast] = useState("");
  const [isSquatting, setIsSquatting] = useState(false);

  const noBtnRef = useRef(null);

  const showToast = (msg, soundType = 'sparkle') => {
    setToast(msg);
    if (soundType) playSound(soundType);
    setTimeout(() => setToast(""), 4000);
  };

  const coupons = [
    { title: "🥟 Infinite Momos Feast Pass", desc: "No limits, full spicy chutney, and sweet talk. Fully sponsored by your stupid idiot!" },
    { title: "🤗 Ultimate 10-Minute Cuddle Pass", desc: "Redeemable instantly to absorb all tiredness, fever, and bad mood." },
    { title: "🤐 Silent Listening Session (1 Hr)", desc: "I will keep absolutely quiet and listen to your beautiful voice venting without any argument." },
    { title: "🛍️ No-Questions Shopping Sponsor", desc: "A special pass for a mini wardrobe shopping spree sponsored by yours truly!" }
  ];

  const handleScratch = () => {
    const randomCoupon = coupons[Math.floor(Math.random() * coupons.length)];
    setScratchedCoupon(randomCoupon);
    showToast("✨ Special Love Coupon Unlocked for My Doll!", 'chime');
  };

  const handleSquat = () => {
    setIsSquatting(true);
    setSquatCount((prev) => {
      const next = prev + 1;
      if (next === 1) showToast("Aapka dono kaan pakda hua hai... sorry cutie 🥺", 'bounce');
      else if (next === 5) showToast("5 Uthak-Baithak done! Phew, bacha gussa thanda ho raha hai? 🥵", 'bounce');
      else if (next === 10) showToast("10 squats done! Pain but I fully deserve this for ruining the mood! 😭", 'bounce');
      else if (next === 20) showToast("20 completed! My legs are shaking but my heart feels lighter! ❤️", 'chime');
      return next;
    });
    setTimeout(() => setIsSquatting(false), 500);
  };

  const handleNoDodge = (e) => {
    if (e) e.preventDefault();
    const boxWidth = 220;
    const boxHeight = 120;
    const randomX = Math.floor(Math.random() * boxWidth) - boxWidth / 2;
    const randomY = Math.floor(Math.random() * boxHeight) - boxHeight / 2;
    setNoBtnPos({ x: randomX, y: randomY, isMoved: true });
    
    const sweetExcuses = [
      "Access Denied! 😜",
      "No clicking this button today, my world! 🙅‍♀️",
      "Gussa thanda kar ke YES dabao na bacha! 🥺",
      "Sorry, this button has gone on strike! 😂",
      "Error 404: No Button is feeling too shy! 👉👈",
      "Try again! Sweetu please click YES! ❤️"
    ];
    showToast(sweetExcuses[Math.floor(Math.random() * sweetExcuses.length)], 'bounce');
  };

  const handleYes = () => {
    setAccepted(true);
    showToast("I love you infinitely, my sweetu! 😭❤️", 'chime');
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-rose-950 via-rose-900 to-pink-900 text-rose-100 flex flex-col items-center justify-between p-4 font-sans select-none overflow-x-hidden relative transition-colors duration-500">
      <RomanticFloaters />

      {/* Floating Sparkly Toast */}
      {toast && (
        <div className="fixed top-6 left-1/2 -translate-x-1/2 z-50 bg-white/95 border-2 border-rose-500 text-rose-600 px-6 py-3.5 rounded-full shadow-2xl flex items-center space-x-2 animate-bounce text-sm font-bold max-w-xs md:max-w-md text-center">
          <span>💖</span>
          <span>{toast}</span>
        </div>
      )}

      {/* Romantic Header */}
      <header className="w-full max-w-xl mx-auto text-center py-4 z-10">
        <h1 className="text-3xl md:text-4xl font-black text-transparent bg-clip-text bg-gradient-to-r from-rose-200 via-pink-300 to-rose-100 tracking-wide font-serif drop-shadow-[0_2px_10px_rgba(244,63,94,0.4)]">
          My Sweetu's Love Station ❤️
        </h1>
        <p className="text-xs md:text-sm text-pink-300 font-bold mt-1.5 uppercase tracking-widest">
          A magical red corner filled with surprises for my gorgeous doll
        </p>
      </header>

      {/* Navigation Tab Bar */}
      <main className="w-full max-w-xl mx-auto flex-grow my-2 z-10 space-y-6">
        
        <div className="bg-white/10 backdrop-blur-md p-1.5 rounded-2xl shadow-[0_4px_30px_rgba(244,63,94,0.15)] border border-rose-500/20 flex justify-between text-xs md:text-sm font-bold text-rose-200">
          <button 
            onClick={() => { setActiveTab('feelings'); showToast("Apologizing from the bottom of my heart... 🥺", "chime"); }}
            className={`flex-1 py-3 rounded-xl transition-all flex flex-col items-center justify-center space-y-1 ${activeTab === 'feelings' ? 'bg-gradient-to-r from-rose-500 to-pink-500 text-white shadow-md' : 'hover:bg-rose-500/10'}`}>
            <span className="text-lg">💝</span>
            <span>Feelings</span>
          </button>
          
          <button 
            onClick={() => { setActiveTab('realizations'); showToast("I have realized so much, sweetu... 🥺❤️", "chime"); }}
            className={`flex-1 py-3 rounded-xl transition-all flex flex-col items-center justify-center space-y-1 ${activeTab === 'realizations' ? 'bg-gradient-to-r from-rose-500 to-pink-500 text-white shadow-md' : 'hover:bg-rose-500/10'}`}>
            <span className="text-lg">📜</span>
            <span>My Realization</span>
          </button>

          <button 
            onClick={() => { setActiveTab('verdict'); showToast("The Verdict Page... 🥺", "chime"); }}
            className={`flex-1 py-3 rounded-xl transition-all flex flex-col items-center justify-center space-y-1 ${activeTab === 'verdict' ? 'bg-gradient-to-r from-rose-500 to-pink-500 text-white shadow-md' : 'hover:bg-rose-500/10'}`}>
            <span className="text-lg">⚖️</span>
            <span>The Verdict</span>
          </button>
        </div>

        {/* TAB 1: FEELINGS & APOLOGY (All main interactive widgets placed on page 1) */}
        {activeTab === 'feelings' && (
          <div className="space-y-6 animate-fadeIn">
            
            {/* Interactive Doll Expression Toy */}
            <div className="bg-white/5 backdrop-blur-md rounded-3xl p-5 shadow-xl border border-rose-500/20 text-center space-y-3">
              <span className="text-xs uppercase tracking-widest font-extrabold text-pink-300">Surprise: Tap To Poke Me & Change Mood!</span>
              <div 
                onClick={() => {
                  const moods = ['pouty', 'smile', 'blushing', 'angry'];
                  const nextMood = moods[Math.floor(Math.random() * moods.length)];
                  setMood(nextMood);
                  showToast(nextMood === 'angry' ? "Uff gussa! Sorry cutie 🥺" : "Hehe, that tickles! 🌸", 'sparkle');
                }}
                className="w-24 h-24 mx-auto bg-gradient-to-tr from-rose-500/30 to-pink-500/40 rounded-full flex items-center justify-center cursor-pointer transform hover:scale-110 active:scale-95 transition-all shadow-lg border border-pink-400/30 relative">
                
                {/* Dynamically changing SVG expression doll */}
                <svg className="w-16 h-16 text-pink-200" viewBox="0 0 100 100" fill="currentColor">
                  <circle cx="50" cy="50" r="45" fill="none" stroke="currentColor" strokeWidth="4" />
                  {/* Eyes */}
                  {mood === 'angry' && (
                    <>
                      <path d="M 25,35 L 40,40" stroke="currentColor" strokeWidth="4" strokeLinecap="round" />
                      <path d="M 75,35 L 60,40" stroke="currentColor" strokeWidth="4" strokeLinecap="round" />
                      <circle cx="35" cy="48" r="5" />
                      <circle cx="65" cy="48" r="5" />
                    </>
                  )}
                  {mood === 'pouty' && (
                    <>
                      <circle cx="35" cy="45" r="4" />
                      <circle cx="65" cy="45" r="4" />
                      <path d="M 35,50 Q 35,62 31,60" fill="none" stroke="#f472b6" strokeWidth="3" strokeLinecap="round" />
                      <path d="M 65,50 Q 65,62 69,60" fill="none" stroke="#f472b6" strokeWidth="3" strokeLinecap="round" />
                    </>
                  )}
                  {mood === 'smile' && (
                    <>
                      <circle cx="35" cy="42" r="5" />
                      <circle cx="65" cy="42" r="5" />
                      <circle cx="28" cy="48" r="4" fill="#F472B6" />
                      <circle cx="72" cy="48" r="4" fill="#F472B6" />
                    </>
                  )}
                  {mood === 'blushing' && (
                    <>
                      <path d="M 28,42 Q 35,38 42,42" fill="none" stroke="currentColor" strokeWidth="3" strokeLinecap="round" />
                      <path d="M 58,42 Q 65,38 72,42" fill="none" stroke="currentColor" strokeWidth="3" strokeLinecap="round" />
                      <ellipse cx="28" cy="50" rx="8" ry="4" fill="#F472B6" opacity="0.8" />
                      <ellipse cx="72" cy="50" rx="8" ry="4" fill="#F472B6" opacity="0.8" />
                    </>
                  )}

                  {/* Mouths */}
                  {mood === 'angry' && <path d="M 35,70 Q 50,60 65,70" fill="none" stroke="currentColor" strokeWidth="4" strokeLinecap="round" />}
                  {mood === 'pouty' && <circle cx="50" cy="65" r="6" fill="none" stroke="currentColor" strokeWidth="4" />}
                  {mood === 'smile' && <path d="M 35,60 Q 50,75 65,60" fill="none" stroke="currentColor" strokeWidth="4" strokeLinecap="round" />}
                  {mood === 'blushing' && <path d="M 38,58 Q 50,70 62,58" fill="none" stroke="currentColor" strokeWidth="4" strokeLinecap="round" />}
                </svg>
                <span className="absolute -bottom-2 bg-pink-600 text-white font-black text-[9px] px-2 py-0.5 rounded-full uppercase tracking-wider animate-bounce">
                  Poke Me!
                </span>
              </div>
              <p className="text-xs text-pink-300 font-bold mt-1">
                Your Doll is: {mood === 'angry' ? 'Upset at your silly mood swings 😡' : mood === 'pouty' ? 'Feeling sad & emotional 🥺' : mood === 'smile' ? 'Smiling a tiny bit! 🥰' : 'Feeling loved & blushing! 👉👈'}
              </p>
            </div>

            {/* Sincere Apology Card */}
            <div className="bg-gradient-to-r from-rose-950/40 to-pink-950/40 backdrop-blur-md rounded-3xl p-6 shadow-xl border border-rose-500/20 space-y-4">
              <div className="flex items-center space-x-3 text-pink-400">
                <span className="text-2xl">✨</span>
                <h2 className="text-xl font-extrabold font-serif text-rose-200">To My Dearest Princess,</h2>
              </div>
              <p className="text-sm md:text-base text-rose-100 leading-relaxed font-medium">
                Kal raat aur aaj sham jo bhi hua, wo sab mere stupid <span className="text-pink-400 font-bold">mood swings</span> ki wajah se tha. Main chid-chida ho gaya tha aur bina soche-samjhe maine dher saari bewakoofiyan bol di. Mujhe sach me bohot bura lag raha hai bacha...
              </p>
              <p className="text-sm md:text-base text-rose-100 leading-relaxed font-medium">
                Please kabhi yeh mat socho ki mujhe tumhare efforts nahi dikhte ya main unhe halka samajhta hu. Mere chid-chidepan me maine jo bhi gussa nikala, wo meri zindagi ki sabse badi mistake thi.
              </p>
            </div>

            {/* Anti-Robot Treaty (Human vs Robot Toggle) */}
            <div className="bg-white/5 backdrop-blur-md rounded-3xl p-5 shadow-xl border border-rose-500/20 space-y-4">
              <h3 className="text-sm md:text-base font-extrabold text-pink-300 text-center">🤝 The Anti-Robot Pact</h3>
              <p className="text-xs text-rose-200 leading-relaxed text-center px-4">
                Bacha, mujhe koi emotionless, perfect robot nahi chahiye jo kabhi naraz na ho. Mujhe tumhara pyara gussa, tumhari pyari nok-jhok, aur tumhare raw human emotions hi chahiye... kyunki unhi ke sath toh tum complete ho.
              </p>

              <div className="p-4 bg-rose-900/40 rounded-2xl flex items-center justify-between border border-rose-500/20 max-w-sm mx-auto">
                <div className="text-left">
                  <span className="text-[10px] uppercase tracking-wider font-bold text-pink-400">Status:</span>
                  <p className="font-extrabold text-sm text-rose-100">
                    {emotionsEnabled ? "❤️ Real & Emotional Sweetu Allowed" : "🤖 Warning: Artificial Robot Active"}
                  </p>
                </div>
                <button
                  onClick={() => {
                    setEmotionsEnabled(!emotionsEnabled);
                    showToast(emotionsEnabled ? "Noo! Please don't hide your feelings! 😭" : "Yes! Always stay the real you! ❤️", 'sparkle');
                  }}
                  className={`w-14 h-8 flex items-center rounded-full p-1 cursor-pointer transition-colors duration-300 ${emotionsEnabled ? 'bg-pink-500' : 'bg-gray-600'}`}
                >
                  <div className={`bg-white w-6 h-6 rounded-full shadow-md transform duration-300 ${emotionsEnabled ? 'translate-x-6' : ''}`} />
                </button>
              </div>
            </div>

            {/* Squat Saza Tracker (Uthak-Baithak) */}
            <div className="bg-white/5 backdrop-blur-md rounded-3xl p-5 shadow-xl border border-rose-500/20 text-center space-y-4">
              <span className="text-4xl">🏋️‍♂️</span>
              <h3 className="text-base md:text-lg font-extrabold text-rose-200">Ear-Holding Squat Saza</h3>
              <p className="text-xs text-rose-300">
                You walked so much just to save up money to feed me momos. Tap below to make me do squats as punishment for my bad mood!
              </p>

              <div className="h-28 flex items-center justify-center relative">
                <div className={`transition-transform duration-150 ${isSquatting ? 'scale-y-50 translate-y-6' : 'scale-y-100'}`}>
                  <svg className="w-16 h-16 text-pink-400" viewBox="0 0 100 100" fill="none" stroke="currentColor" strokeWidth="6" strokeLinecap="round">
                    <circle cx="50" cy="20" r="10" fill="currentColor" />
                    <path d="M 30,20 L 40,20 L 40,30" />
                    <path d="M 70,20 L 60,20 L 60,30" />
                    <path d="M 50,30 L 50,60" />
                    <path d="M 50,60 L 35,80 L 30,95" />
                    <path d="M 50,60 L 65,80 L 70,95" />
                  </svg>
                </div>
                <div className="absolute top-1 right-2 bg-rose-600 text-white font-bold px-2.5 py-0.5 rounded-full text-[10px] animate-pulse">
                  SO SORRY!
                </div>
              </div>

              <div className="space-y-2">
                <button 
                  onClick={handleSquat}
                  className="w-full bg-gradient-to-r from-rose-500 to-pink-500 hover:from-rose-600 hover:to-pink-600 text-white font-black py-3 rounded-2xl shadow-lg active:scale-95 text-xs md:text-sm">
                  Make Me Do 1 Squat! 🥵
                </button>
                <div className="flex justify-between items-center text-xs font-bold text-pink-300 px-2 mt-1">
                  <span>Squats Done: {squatCount}</span>
                  <span>Target: 20 Saza!</span>
                </div>
              </div>
            </div>

            {/* Secret Mystery Coupon Generator */}
            <div className="bg-white/5 backdrop-blur-md rounded-3xl p-5 shadow-xl border border-rose-500/20 text-center space-y-4">
              <span className="text-3xl">🎁</span>
              <h3 className="text-base font-extrabold text-pink-300">Surprise Love Coupon Generator</h3>
              <p className="text-xs text-rose-200 leading-relaxed px-4">
                Redeem an official relationship pass that your boyfriend is legally obligated to fulfill!
              </p>

              {scratchedCoupon ? (
                <div className="p-4 bg-gradient-to-r from-rose-600 to-pink-600 text-white rounded-2xl shadow-inner border border-rose-400 animate-fadeIn space-y-2">
                  <span className="text-[10px] bg-white/20 text-white px-2 py-0.5 rounded-full font-bold uppercase tracking-widest">Coupon Redeemed!</span>
                  <h4 className="font-extrabold text-base">{scratchedCoupon.title}</h4>
                  <p className="text-xs text-rose-100">{scratchedCoupon.desc}</p>
                </div>
              ) : null}

              <button 
                onClick={handleScratch}
                className="w-full bg-gradient-to-r from-pink-500 to-rose-500 hover:from-pink-600 hover:to-rose-600 text-white font-extrabold py-3 px-6 rounded-2xl shadow-md active:scale-95 transition-all text-xs md:text-sm">
                Generate A Mystery Coupon ✨
              </button>
            </div>

          </div>
        )}

        {/* TAB 2: MY REALIZATIONS (Cute Love Scrapbook Diary Entry) */}
        {activeTab === 'realizations' && (
          <div className="bg-gradient-to-tr from-rose-950/80 to-pink-900/80 rounded-3xl p-6 md:p-8 shadow-2xl border border-pink-500/30 space-y-6 animate-fadeIn relative">
            
            <div className="absolute -top-3 left-6 bg-pink-500 text-white text-[10px] font-black tracking-widest uppercase px-3 py-1 rounded-md shadow-md transform -rotate-2">
              📌 Secret Love Diary
            </div>

            <div className="text-center space-y-2">
              <span className="text-5xl animate-pulse block">🌸</span>
              <h2 className="text-2xl font-black text-rose-200 font-serif">What My Heart Knows...</h2>
              <p className="text-xs text-rose-300 font-semibold leading-relaxed px-2">
                Bacha, mujhe bohot acche se pata hai aapne mere liye kya kya kiya hai. Chup-chaap jo koshish aapne bina jataye mere liye ki hai, maine unhe apne dil me hamesha ke liye sanjo rakha hai. ✨
              </p>
            </div>

            {/* Realization Cards Grid */}
            <div className="space-y-6">
              
              {/* Card 1: Earphones & Momos Sacrifice */}
              <div 
                onClick={() => { playSound('sparkle'); }}
                className="group bg-white/5 hover:bg-rose-500/10 border border-rose-500/20 p-5 rounded-2xl cursor-pointer transition-all duration-300 shadow-md transform hover:-translate-y-1 relative overflow-hidden">
                <div className="absolute top-0 right-0 bg-pink-500/20 text-pink-300 font-bold text-[9px] px-2.5 py-1 rounded-bl-xl uppercase tracking-wider">
                  Pure Love 💖
                </div>
                <div className="flex items-start space-x-3.5">
                  <div className="bg-rose-900/40 p-3 rounded-xl text-3xl">🥟</div>
                  <div className="flex-grow">
                    <h4 className="font-extrabold text-sm md:text-base text-pink-200">The Hard-Earned Birthday Sacrifice</h4>
                    <p className="text-xs text-rose-100 mt-2 leading-relaxed">
                      Mujhe acche se pata hai aapne kitni mushkil se ek-ek paisa joda taaki mera birthday perfect bane. Aapko apne liye earphones lene the toh aapne <span className="text-pink-400 font-bold underline decoration-wavy">apne liye chhodkar mere liye pyara sa gift liya</span>... aur dhoop aur barish me paidal chalkar jati thi taki mere birthday ke treat ke liye paise save kar sako, jisse tumne mujhe momos khilaye the. 🎧🥟😭
                    </p>
                  </div>
                </div>
              </div>

              {/* Card 2: Coming to meet just to spend time together */}
              <div 
                onClick={() => { playSound('sparkle'); }}
                className="group bg-white/5 hover:bg-rose-500/10 border border-rose-500/20 p-5 rounded-2xl cursor-pointer transition-all duration-300 shadow-md transform hover:-translate-y-1 relative overflow-hidden">
                <div className="absolute top-0 right-0 bg-pink-500/20 text-pink-300 font-bold text-[9px] px-2.5 py-1 rounded-bl-xl uppercase tracking-wider">
                  Quality Time 🌸
                </div>
                <div className="flex items-start space-x-3.5">
                  <div className="bg-rose-900/40 p-3 rounded-xl text-3xl">🏫</div>
                  <div className="flex-grow">
                    <h4 className="font-extrabold text-sm md:text-base text-pink-200">Milne Aane Ka Pyaara Effort</h4>
                    <p className="text-xs text-rose-100 mt-2 leading-relaxed">
                      Ghar par kitna bhi kaam ho, ya kitna bhi busy schedule ho, aap har baar sirf <span className="text-pink-400 font-bold underline decoration-wavy">mere sath thoda sa time spend karne ke liye</span> dhoop aur thakawat ki parwah kiye bina mujhse milne aate ho. Wo har ek pal jo hum saath batate hain, mere liye is duniya me sabse zyada keemti hai! 🥺❤️✨
                    </p>
                  </div>
                </div>
              </div>

            </div>

            <div className="text-center pt-2">
              <p className="text-[10px] text-pink-400 font-bold animate-pulse">
                ✨ Tap on the cards to spread sparkles! ✨
              </p>
            </div>

          </div>
        )}

        {/* TAB 3: THE VERDICT (SEPARATE PAGE WITH THE RUNNING NO BUTTON) */}
        {activeTab === 'verdict' && (
          <div className="bg-white/5 backdrop-blur-md rounded-3xl p-6 shadow-xl border-2 border-rose-500/30 text-center space-y-6 animate-fadeIn relative">
            <span className="text-5xl animate-bounce inline-block">🥺</span>
            <h2 className="text-2xl font-black text-rose-200 font-serif">The Final Verdict</h2>
            <p className="text-sm text-rose-100 leading-relaxed max-w-sm mx-auto font-medium">
              Doll, kal raat aur aaj sham mere stupid mood swings ki wajah se maine jo bhi chid-chidepan me bola, uske liye main dil se sharminda hu. Maine aapki tabiyat kharab hone par sahi se care nahi kiya, uske liye dono kaan pakad ke maafi mangta hu.
            </p>
            <p className="text-xs text-pink-300 font-extrabold italic">
              "Kya aap apne is galti karne wale, par aapse beintehaan pyaar karne wale idiot ko dil se maaf karengi, baby gurl?"
            </p>

            {/* Interactive Decision Box with Running Logic */}
            <div className="flex flex-col sm:flex-row items-center justify-center gap-4 min-h-[140px] relative mt-4">
              
              {/* YES Button */}
              <button 
                onClick={handleYes}
                className="bg-emerald-500 hover:bg-emerald-600 text-white font-black text-lg py-3.5 px-12 rounded-2xl shadow-lg transition-transform hover:scale-105 active:scale-95 w-full sm:w-auto z-10">
                YES! MAAF KIYA 😍
              </button>

              {/* Dodging NO Button */}
              <button 
                ref={noBtnRef}
                onMouseEnter={handleNoDodge}
                onClick={handleNoDodge}
                onTouchStart={handleNoDodge}
                style={noBtnPos.isMoved ? { transform: `translate(${noBtnPos.x}px, ${noBtnPos.y}px)`, position: 'absolute' } : {}}
                className="bg-rose-500 hover:bg-rose-600 text-white font-bold py-3 px-8 rounded-2xl transition-transform duration-200 w-full sm:w-auto z-20">
                NO! 😡
              </button>

            </div>
          </div>
        )}

      </main>

      {/* SUCCESS SCREEN DIALOG */}
      {accepted && (
        <div className="fixed inset-0 z-50 bg-rose-950/95 flex flex-col items-center justify-center p-6 text-center text-white animate-fadeIn">
          <div className="max-w-md space-y-6">
            <div className="text-7xl animate-bounce">💖🎉😭</div>
            <h1 className="text-3xl md:text-4xl font-extrabold font-serif text-transparent bg-clip-text bg-gradient-to-r from-rose-200 to-pink-300">
              I LOVE YOU SO MUCH!
            </h1>
            <p className="text-sm md:text-base text-rose-100 font-medium leading-relaxed">
              Mera dil halka ho gaya! My doll has forgiven her stupid idiot. 😭 Main waada karta hu bacha main aapke struggles aur pyari koshishon ko hamesha dhyan me rakhunga, aapki health check karunga aur aapke sath khada rahunga.
            </p>

            <div className="bg-white/10 text-rose-200 p-4 rounded-2xl shadow-xl space-y-2 border-2 border-dashed border-rose-500/40 text-left">
              <span className="text-[9px] uppercase tracking-widest font-extrabold text-pink-300 block">Official Forgiveness Receipt</span>
              <h4 className="font-extrabold text-base">🎫 Infinite 'No More Mood Swings' Bond</h4>
              <p className="text-xs text-rose-100/80">
                Doll has the right to pull my ears, get endless treats (especially momos!), demand cute gifts, and fight with me whenever she feels like it.
              </p>
            </div>

            <button 
              onClick={() => {
                setAccepted(false);
                showToast("Forever and always! ❤️", 'sparkle');
              }}
              className="bg-gradient-to-r from-rose-500 to-pink-500 text-white font-black py-3 px-8 rounded-2xl shadow-lg hover:from-rose-600 hover:to-pink-600 transition-colors w-full">
              Close & Give Huggy 🤗
            </button>
          </div>
        </div>
      )}

      {/* Footer updated with specified regret text */}
      <footer className="w-full text-center py-4 z-10 text-[10px] text-pink-300 font-bold tracking-widest uppercase">
        designed with unconditional love and regret for my cute Doll
      </footer>
    </div>
  );
}
