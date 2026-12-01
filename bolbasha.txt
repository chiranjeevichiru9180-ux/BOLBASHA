import { createFileRoute, Link } from "@tanstack/react-router";
import { ArrowRight, Mic, Gamepad2, Globe2, GraduationCap, Sparkles, Trophy } from "lucide-react";
import { Button } from "@/components/ui/button";
import { lovable } from "@/integrations/lovable-client";
import { startSignUp } from "@/components/auth-actions";
import { TEACHERS } from "@/lib/catalog";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "BOLBASHA — Your Mother Tongue. Your New World." },
      { name: "description", content: "Learn English, Japanese, German and 35+ languages with AI teachers who explain everything in your own mother tongue." },
      { property: "og:title", content: "BOLBASHA — Your Mother Tongue. Your New World." },
      { property: "og:description", content: "AI language teachers that speak your mother tongue." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

const pairs = [["ಕನ್ನಡ", "English"], ["हिन्दी", "日本語"], ["తెలుగు", "Deutsch"], ["தமிழ்", "Français"], ["മലയാളം", "한국어"], ["বাংলা", "Español"]];
const features = [
  { icon: GraduationCap, title: "AI teacher, your language", text: "Pick a teacher's look, voice and vibe. They explain every concept in your mother tongue." },
  { icon: Mic, title: "Speak out loud", text: "Talk to your teacher with your mic, hear examples spoken back, get live corrections." },
  { icon: Gamepad2, title: "Games that stick", text: "Word matching, translation sprints and fill-the-blank built around your goals." },
  { icon: Trophy, title: "XP, streaks, coins", text: "Daily streaks and XP that keep you showing up — a little every day." },
  { icon: Globe2, title: "39 languages", text: "Modern, regional, indigenous and classical — Sanskrit, Latin, Pali and more." },
  { icon: Sparkles, title: "Real-life scenarios", text: "Practise ordering food, interviews, airports and hotels with role-play." },
];

function Index() {
  const { data: session } = lovable.auth.useSession();
  return (
    <main>
      <section className="relative overflow-hidden">
        <div className="absolute inset-0 bg-hero" aria-hidden="true" />
        <div className="relative mx-auto grid max-w-7xl gap-12 px-4 py-20 lg:grid-cols-2 lg:py-28">
          <div className="flex flex-col justify-center">
            <span className="mb-5 inline-flex w-fit items-center gap-2 rounded-full border border-border bg-card/70 px-3 py-1 text-xs font-semibold text-muted-foreground backdrop-blur">
              <span className="h-2 w-2 rounded-full bg-accent" /> No English middle-man. Ever.
            </span>
            <h1 className="font-display text-5xl font-bold leading-[1.05] tracking-tight sm:text-6xl lg:text-7xl">
              Your Mother Tongue.<br /><span className="text-brand">Your New World.</span>
            </h1>
            <p className="mt-6 max-w-xl text-lg text-muted-foreground">
              BOLBASHA pairs you with an AI teacher who explains a new language in the language you dream in. Kannada to English, Hindi to Japanese — any direction.
            </p>
            <div className="mt-8 flex flex-wrap gap-3">
              {session ? (
                <Button asChild size="lg" className="bg-brand text-primary-foreground shadow-glow">
                  <Link to="/dashboard">Continue learning <ArrowRight className="ml-1 h-4 w-4" /></Link>
                </Button>
              ) : (
                <Button size="lg" className="bg-brand text-primary-foreground shadow-glow" onClick={() => startSignUp()}>
                  Start learning free <ArrowRight className="ml-1 h-4 w-4" />
                </Button>
              )}
              <Button asChild size="lg" variant="outline"><Link to="/pricing">See plans · from ₹25/week</Link></Button>
            </div>
          </div>
          <div className="relative">
            <div className="rounded-3xl border border-border bg-card/80 p-6 shadow-glow backdrop-blur">
              <div className="flex items-center gap-3">
                <span className="grid h-12 w-12 place-items-center rounded-2xl bg-brand text-2xl">{TEACHERS[0]!.emoji}</span>
                <div><p className="font-semibold">{TEACHERS[0]!.name}</p><p className="text-xs text-muted-foreground">Your AI teacher · speaks Kannada & English</p></div>
                <span className="ml-auto rounded-full bg-accent px-2 py-0.5 text-xs font-semibold text-accent-foreground">LIVE</span>
              </div>
              <div className="mt-6 space-y-3 text-sm">
                <p className="ml-auto w-fit max-w-[85%] rounded-2xl rounded-br-sm bg-primary px-4 py-2 text-primary-foreground">ನನಗೆ ಇಂಗ್ಲಿಷ್ ಮಾತನಾಡಲು ಕಲಿಸಿ.</p>
                <div className="w-fit max-w-[85%] rounded-2xl rounded-bl-sm bg-muted px-4 py-2">
                  <p>ಖಂಡಿತ! ಮೊದಲು ಸರಳ ಶುಭಾಶಯದಿಂದ ಆರಂಭಿಸೋಣ. ಇದನ್ನು ಹೇಳಿ:</p>
                  <p className="mt-2 font-display text-lg font-semibold text-primary">"Good morning! How are you?"</p>
                  <p className="text-xs text-muted-foreground">ಗುಡ್ ಮಾರ್ನಿಂಗ್! ಹೌ ಆರ್ ಯು?</p>
                </div>
              </div>
            </div>
            <div className="mt-6 flex flex-wrap gap-2">
              {pairs.map(([a, b]) => (
                <span key={a} className="rounded-full border border-border bg-card px-3 py-1 text-sm">{a} <span className="text-primary">→</span> {b}</span>
              ))}
            </div>
          </div>
        </div>
      </section>

      <section className="mx-auto max-w-7xl px-4 py-20">
        <h2 className="font-display text-3xl font-bold sm:text-4xl">Everything you need to actually speak.</h2>
        <div className="mt-10 grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
          {features.map((f) => (
            <div key={f.title} className="rounded-3xl border border-border bg-card p-6 transition-transform hover:-translate-y-1">
              <span className="grid h-11 w-11 place-items-center rounded-2xl bg-secondary text-primary"><f.icon className="h-5 w-5" /></span>
              <h3 className="mt-4 font-display text-lg font-semibold">{f.title}</h3>
              <p className="mt-2 text-sm text-muted-foreground">{f.text}</p>
            </div>
          ))}
        </div>
      </section>

      <footer className="border-t border-border py-10 text-sm text-muted-foreground">
        <div className="mx-auto flex max-w-7xl flex-wrap justify-between gap-4 px-4">
          <p>© 2026 BOLBASHA. Your Mother Tongue. Your New World.</p>
          <div className="flex gap-4"><Link to="/languages">Languages</Link><Link to="/pricing">Pricing</Link><Link to="/privacy">Privacy</Link></div>
        </div>
      </footer>
    </main>
  );
}
