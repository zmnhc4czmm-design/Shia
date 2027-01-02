function renderNav(activeName){
  const activeGroup = GRUPPEN.find(g => g.items.includes(activeName)) || GRUPPEN[0];
  groupNav.textContent = "";
  GRUPPEN.forEach(g => {
    const b = document.createElement("button");
    b.className = "group-btn";
    b.setAttribute("role", "tab");
    b.setAttribute("aria-selected", g.id === activeGroup.id ? "true" : "false");
    b.textContent = g.label;
    b.onclick = () => zeige(g.items[0]);
    groupNav.append(b);
  });
  subNav.textContent = "";
  activeGroup.items.forEach(name => {
    const b = document.createElement("button");
    b.className = "mini";
    b.setAttribute("aria-pressed", name === activeName ? "true" : "false");
    b.textContent = name;
    b.onclick = () => zeige(name);
    subNav.append(b);
  });
}

function zeige(name){
  stopSpeech();
  renderNav(name);
  if (name === "Start") return zeigeStart();
  if (name === "Alphabet") return zeigeAlphabet();
  if (name === "Buchstaben-Übung") return zeigeBuchstabenUebung();
  if (name === "Libanesisch") return zeigeLibanesisch();
  if (name === "Quiz") return auswahl();
  if (name === "Ergebnisse") return ergebnisse();
  if (name === "Suren") return zeigeSuren();
  box.textContent = "";
  (seiten[name] || geschichten[name]).forEach(([titel, text]) => {
    const d = el("details", "", box); el("summary", titel, d); el("p", text, d);
  });
}

renderHud();
zeige("Start");
</script>
</body>
</html>
}


