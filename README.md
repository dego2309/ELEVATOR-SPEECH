import React from "react";
import { motion } from "framer-motion";
import { QRCodeCanvas } from "qrcode.react";

export default function ElevatorPitch() {
  const content = {
    title: "Elevator Speech — დემეტრე კვანტალიანი",
    intro: `გამარჯობა, მე ვარ დემეტრე კვანტალიანი, 19 წლის.
ვსწავლობ GIPA-ში ბიზნესის ადმინისტრირების ბაკალავრიატზე, სადაც ყოველდღიურად ვიღრმავებ ცოდნას მენეჯმენტის, ფინანსების და მარკეტინგის სფეროებში.

ბიზნესისადმი ინტერესი ბავშვობიდან მქონდა — ყოველთვის მიზიდავდა ის, როგორ იქმნება იდეიდან რეალური პროდუქტი, როგორ იღებენ მენეჯერები სტრატეგიულ გადაწყვეტილებებს და როგორ ვითარდება ორგანიზაცია სწორი გუნდის მეშვეობით.

ამ ინტერესმა მიბიძგა, რომ დავიწყე საკუთარი ბიზნესი, რომელიც დღეს წარმატებით ფუნქციონირებს. ეს გამოცდილება ჩემთვის რეალური პრაქტიკაა: მასწავლა დროის ეფექტური მართვა, ლიდერობა, პასუხისმგებლობის აღება, კომუნიკაცია და ფინანსური გადაწყვეტილებების დამოუკიდებლად მიღება.

მიუხედავად იმისა, რომ ჩემი ბიზნესი კარგად მუშაობს, მინდა შევისწავლო მეტი და მივიღო გამოცდილება უფრო ფართო პროფესიულ გარემოში. სწორედ ამიტომ მინდა თქვენი ყურადღება — მსურს ვიყო გუნდის ნაწილი, სადაც შემიძლია გავაზიმო ჩემი იდეები, ისწავლო პროფესიონალებისგან და დავხვეწო ჩემი უნარები ისე, რომ შევიტანო რეალური ღვაწლი გუნდში და კომპანიაში.

მჯერა, რომ შრომით, ინიციატივით და სწავლის მუდმივი სურვილით შეგვიძლია ერთად შევქმნათ შედეგები, რომლებიც ორივეს განვითარებას შეუწყობს ხელს.
`,
    pop: [
      "ძლიერი მოტივაცია და სწავლების სურვილი",
      "ბაზრის და მომხმარებლის ძირითადი გაგება",
      "ფინანსური და მარკეტინგული საფუძვლების თეორიული ცოდნა და პრაქტიკული გამოყენების სურვილი",
    ],
    pod: [
      "უკვე მაქვს საკუთარი ბიზნესის მართვის რეალური გამოცდილება 19 წლის ასაკში",
      "თეორიულ ცოდნას ყოველდღიურად ვვრცელებ პრაქტიკულ საქმიანობაში",
      "პასუხისმგებლობა ყველა ოპერაციულ საკითხში — ფინანსები, მარკეტინგი, კლიენტებთან ურთიერთობა",
    ],
    usp: [
      "ვაერთიანებ ახალგაზრდულ ენთუზიაზმს, პრაქტიკულ გამოცდილებას და აქტიურ სწავლულობას",
      "მე არ ველოდები შანსს — საკუთარ შესაძლებლობებს თავად ვქმნი",
      "ენერგია და ინიციატივა, რომელიც წაადგება როგორც ჯგუფს, ისე კომპანიას",
    ],
    engVersion: `Hello, my name is Demetre Kvantaliani. I am 19 years old and currently studying Business Administration at GIPA University. Since childhood, I’ve been passionate about understanding how ideas become real businesses — how strategy, teamwork, and innovation come together to create value.

I started my own business at an early age, which is now operating successfully. This hands-on experience taught me leadership, responsibility, time management, and communication. Although my business is doing well, I want to grow further, gain new knowledge, and challenge myself in a professional environment where I can learn from others while contributing my energy and creativity.

My goal is to bring enthusiasm, initiative, and strategic thinking to a team that values growth and collaboration.`
  };

  const [copied, setCopied] = React.useState(false);

  function handleCopy() {
    const textToCopy = [
      content.title,
      content.intro,
      "POP:\n" + content.pop.join("\n"),
      "POD:\n" + content.pod.join("\n"),
      "USP:\n" + content.usp.join("\n"),
      "English Version:\n" + content.engVersion,
    ].join("\n\n");
    navigator.clipboard.writeText(textToCopy).then(() => {
      setCopied(true);
      setTimeout(() => setCopied(false), 2000);
    });
  }

  function handleDownload() {
    const text = [
      content.title,
      content.intro,
      "POP:\n" + content.pop.join("\n"),
      "POD:\n" + content.pod.join("\n"),
      "USP:\n" + content.usp.join("\n"),
      "English Version:\n" + content.engVersion,
    ].join("\n\n");
    const blob = new Blob([text], { type: "text/plain;charset=utf-8" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "Elevator_Speech_Demetre_Kvantaliani.txt";
    a.click();
    URL.revokeObjectURL(url);
  }

  function handlePrint() {
    window.print();
  }

  return (
    <div className="min-h-screen bg-gradient-to-br from-white to-blue-50 p-6 font-sans">
      <div className="max-w-5xl mx-auto">
        <motion.header
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.4 }}
          className="mb-6"
        >
          <div className="rounded-2xl p-6 shadow-lg bg-white">
            <h1 className="text-3xl font-semibold">{content.title}</h1>
            <p className="mt-2 text-sm text-slate-600">
              ინტერაქტიული პრეზენტაცია — გამოიყენეთ ღილაკები ტექსტის გაზიარებისა და შენახვისთვის.
            </p>
            <div className="mt-4 flex gap-3 flex-wrap">
              <button
                onClick={handleCopy}
                className="px-4 py-2 rounded-xl border border-slate-300 bg-white hover:bg-blue-100 transition"
              >
                {copied ? "✅ დაკოპირდა!" : "კოპირება"}
              </button>
              <button
                onClick={handleDownload}
                className="px-4 py-2 rounded-xl border border-slate-300 bg-white hover:bg-blue-100 transition"
              >
                დაუწერო (.txt)
              </button>
              <button
                onClick={handlePrint}
                className="px-4 py-2 rounded-xl border border-slate-300 bg-white hover:bg-blue-100 transition"
              >
                აბეჭდვა / PDF
              </button>
            </div>
          </div>
        </motion.header>

        <main className="space-y-6">
          <motion.section initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ delay: 0.1 }} className="rounded-2xl p-6 bg-white shadow">
            <h2 className="text-2xl font-medium mb-3">პრეზენტაცია</h2>
            <div className="prose max-w-none whitespace-pre-wrap text-slate-700">{content.intro}</div>
          </motion.section>

          <motion.section initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ delay: 0.2 }} className="rounded-2xl p-6 bg-white shadow">
            <h2 className="text-2xl font-medium mb-3">POP — Points of Parity</h2>
            <ul className="list-inside list-disc text-slate-700">
              {content.pop.map((p, i) => (<li key={i} className="py-1">{p}</li>))}
            </ul>
          </motion.section>

          <motion.section initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ delay: 0.3 }} className="rounded-2xl p-6 bg-white shadow">
            <h2 className="text-2xl font-medium mb-3">POD — Points of Difference</h2>
            <ul className="list-inside list-disc text-slate-700">
              {content.pod.map((p, i) => (<li key={i} className="py-1">{p}</li>))}
            </ul>
          </motion.section>

          <motion.section initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ delay: 0.4 }} className="rounded-2xl p-6 bg-white shadow">
            <h2 className="text-2xl font-medium mb-3">USP — Unique Selling Proposition</h2>
            <ul className="list-inside list-disc text-slate-700">
              {content.usp.map((p, i) => (<li key={i} className="py-1">{p}</li>))}
            </ul>
          </motion.section>

          <motion.section initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ delay: 0.5 }} className="rounded-2xl p-6 bg-white shadow">
            <h2 className="text-2xl font-medium mb-3">English Version</h2>
            <div className="prose max-w-none whitespace-pre-wrap text-slate-700">{content.engVersion}</div>
          </motion.section>

          <motion.section initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ delay: 0.6 }} className="rounded-2xl p-6 bg-white shadow text-center">
            <h2 className="text-xl font-medium mb-3">გააზიარე ან გადმოწერე ტექსტი</h2>
            <QRCodeCanvas
              value="https://demetre-gipa-pitch.netlify.app" // შეცვალე შენი რეალური ბმულით
              size={120}
            />
            <p className="mt-2 text-sm text-slate-500">
              დასკანე QR კოდი, რომ იხილო ან ჩამოტვირთო პრეზენტაცია ონლაინ.
            </p>
          </motion.section>
        </main>

        <footer className="mt-8 text-center text-sm text-slate-500">
          React ინტერაქტიული პრეზენტაცია ChatGPT-ს მიერ — დემეტრე კვანტალიანისთვის 💼
        </footer>
      </div>
    </div>
  );
}
