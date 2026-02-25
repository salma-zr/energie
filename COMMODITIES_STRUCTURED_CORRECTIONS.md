# Commodities (Energy / Metals / Agri) - Structuration du cours et correction des 3 annales

## Materiel traite

- `COMMOS2026_cours.pdf` (161 pages)
- `commos_2023_p_f.pdf`
- `commos_2024_p_f.pdf`
- `commos_2025_p_f.pdf`

> Note: le support fourni est tres centre **energie** (oil/gas/power). J'ajoute les cadres "commodities generiques" (convenience yield, Gibson-Schwartz, Schwartz-Smith, etc.) pour preparer un examen quant de haut niveau.

---

# PARTIE 1 - COURSE STRUCTURING

## 1) Reorganisation logique du cours

## Bloc A - Economie physique et microstructure des marches

1. Ecosysteme energie: petrole, gaz, charbon, electricite, transition energetique.  
2. Chaine physique: production, transport, stockage, distribution.  
3. Role central des contraintes physiques (stockage, interconnexions, indisponibilites).  
4. Merit order, formation du spot, episodes de prix extremes (pics, prix negatifs).

## Bloc B - Produits de marche et absence d'arbitrage

1. Forwards/futures, swaps, options vanilles.  
2. Spreads (geo, temporel, inter-energie) et actifs physiques vus comme options.  
3. Spot vs forward curve, contango/backwardation, effet Samuelson.

## Bloc C - Modelisation stochastique

1. Modeles forward (ex: Clewlow-Strickland, 1 facteur).  
2. Modeles spot (log-OU, modeles a spikes, modeles gaussiens/Bachelier).  
3. Lien spot-forward via mesure neutre au risque.  
4. Mesure historique P vs mesure de pricing Q.

## Bloc D - Valorisation des actifs optionnels physiques

1. Swing / Take-or-Pay (stochastic control).  
2. Stockage gaz (spreads temporels + contraintes d'injection/soutirage + inventaire).  
3. Centrales electriques (spark spread, simulation/programmation dynamique, Monte Carlo).

## Bloc E - Couverture et risque

1. Couverture lineaire (forwards) vs couverture dynamique.  
2. Risque prix, risque volume, risque structurel.  
3. Mesures de risque (VaR, CVaR), indicateurs de valeur (intrinseque/couvrable/moyenne).

---

## 2) Principaux cadres de modelisation (spot / forward / stockage / equilibre)

## 2.1 Spot models

1. **Log-OU (mean reversion en log-prix)**  
   \[
   d\ln S_t = \kappa(m_t-\ln S_t)dt+\sigma dW_t
   \]
   - Capture retour a la moyenne, positivite de \(S_t\), volatilite court terme elevee.

2. **Modeles avec spikes (power)**  
   Ex dans annale 2024:
   \[
   \widetilde S_t = f_\alpha(\ln S_t),\quad f_\alpha(x)=(1+\alpha x)^{1/\alpha}
   \]
   (avec troncature numerique).
   - Capture queues droites et pics de prix.

3. **Bachelier/gaussien pour spreads**  
   - Utile quand spread ou prix peuvent etre negatifs.

## 2.2 Forward models

1. **Clewlow-Strickland (1 facteur gaussien sous Q)**  
   \[
   \frac{dF_{t,T}}{F_{t,T}}=\sigma e^{-\theta(T-t)}dW_t^Q
   \]
   - Vol de la courbe decroissante avec la maturite (Samuelson).
   - Permet une forme explicite de \(F_{t,T}\), et un spot associe \(S_t=F_{t,t}\).

2. **Modele HJM commodity (multi-facteurs)**  
   \[
   dF_{t,T}=F_{t,T}\sum_{i=1}^n \sigma_i(t,T)\,dW_t^{Q,i}
   \]
   - Framework pratique pour calibration de toute la courbe.

## 2.3 Storage-based models

1. **Kaldor-Working-Brennan / cost-of-carry avec convenience yield**  
   \[
   F_{t,T}=S_t\exp\!\big((r+u-y_t)(T-t)\big)
   \]
   - \(u\): cout de stockage, \(y_t\): convenience yield.
   - Backwardation si convenience yield eleve (souvent inventaires bas).

2. **Valorisation d'un stockage comme controle optimal**  
   \[
   V_t(s,q)=\sup_{u\in\mathcal U(q)}\mathbb E_t^Q\!\left[\sum_k \Pi_k(S_{t_k},u_k)+V_{t_{k+1}}(S_{t_{k+1}},q_{k+1})\right]
   \]
   - Etat: prix + inventaire.
   - Controle: injection/soutirage.
   - C'est le coeur economique du stockage.

## 2.4 Equilibrium models

- Offre/demande + contraintes physiques (infrastructure, maintenance, intermittence).
- Merit order et rarete expliquent niveau du spot et formes de courbe.
- Version structurelle: prix derives des couts marginaux et contraintes systeme.

## 2.5 Reduced-form vs structural

- **Reduced-form**: modeliser directement \(S_t\), \(F_{t,T}\), spreads (OU, lognormal, Bachelier, HJM).  
  + Avantage: calibrable/rapide.  
  + Limite: interpretation physique parfois indirecte.

- **Structural**: modeliser actifs/reseaux/inventaires/dispatch.  
  + Avantage: interpretation economique forte.  
  + Limite: plus lourd numeriquement.

---

## 3) Definitions, propositions, formules coeur

## 3.1 Definitions

- **Spot** \(S_t\): prix livraison immediate (ou day-ahead selon marche).  
- **Forward** \(F_{t,T}\): prix fixe a \(t\) pour livraison \(T\).  
- **Convenience yield** \(y_t\): benefice non monetaire de detenir l'inventaire physique.  
- **Storage cost** \(u\): cout portage physique (financier + operationnel).  
- **Risk premium**:
  \[
  \pi_{t,T}= \mathbb E_t^P[S_T]-F_{t,T}
  \]
- **Backwardation**: \(F_{t,T}<S_t\) (souvent inventaire faible / convenience yield fort).  
- **Contango**: \(F_{t,T}>S_t\) (portage domine).

## 3.2 Propositions/formules no-arbitrage

1. **Forward pricing (avec carry)**  
   \[
   F_{t,T}=S_t\exp\!\big((r+u-y_t)(T-t)\big)
   \]

2. **Sous Q (numeraire money market, r=0 pour simplifier)**  
   \[
   F_{t,T}=\mathbb E_t^Q[S_T]
   \]
   et \((F_{t,T})_{t\le T}\) est martingale (si integrabilite).

3. **Call-put parity (maturite T, taux nul)**  
   \[
   C_t-P_t=F_{t,T}-K
   \]

## 3.3 Clewlow-Strickland -> solution explicite

Pour \(dF_{t,T}/F_{t,T}=\sigma e^{-\theta(T-t)}dW_t^Q\):
\[
\ln F_{t,T}=\ln F_{0,T}
-\frac{\sigma^2}{4\theta}\!\left(e^{-2\theta(T-t)}-e^{-2\theta T}\right)
+\sigma\!\int_0^t e^{-\theta(T-s)}dW_s^Q
\]

Puis \(S_t=F_{t,t}\):
\[
S_t=F_{0,t}\exp\!\left(
\sigma\!\int_0^t e^{-\theta(t-s)}dW_s^Q
-\frac{\sigma^2}{4\theta}(1-e^{-2\theta t})
\right)
\]

## 3.4 OU/CIR/Affine/Feynman-Kac (boite a outils)

- **OU**: \(dX_t=\kappa(\bar x-X_t)dt+\sigma dW_t\) (gaussien, mean reverting).  
- **CIR**: \(dX_t=\kappa(\bar x-X_t)dt+\eta\sqrt{X_t}dW_t\) (positivite sous condition de Feller).  
- **Affine**: esperances exponentielles de forme \(\exp(A(\tau)+B(\tau)X_t)\).  
- **Feynman-Kac**: relie PDE de pricing a esperance conditionnelle sous Q.

---

## 4) Outils mathematiques centraux et role economique

1. **Changement de mesure (P -> Q, Girsanov)**  
   - Sert a separer prediction (P) et valorisation sans arbitrage (Q).  
   - Sous P:
     \[
     \frac{dF_{t,T}}{F_{t,T}}=\lambda_t(T)\sigma(t,T)dt+\sigma(t,T)dW_t^P
     \]
     Sous Q:
     \[
     \frac{dF_{t,T}}{F_{t,T}}=\sigma(t,T)dW_t^Q
     \]

2. **Martingale sous Q**  
   - Cle du pricing d'options et forwards.

3. **No-arbitrage forward pricing**  
   - Cle du lien spot/inventaire/portage/convenience yield.

4. **Mean reversion**  
   - Traduction de forces economiques: arbitrage physique, substitution, contraintes de cout marginal.

5. **Feynman-Kac / PDE**  
   - Quand payoff europeen et Markovien, prix = solution PDE.

6. **Programmation dynamique**  
   - Essentielle des qu'il y a un controle (swing, stockage, centrale).

---

## 5) Intuition economique profonde (ce qu'il faut vraiment comprendre)

1. **Pourquoi commodities != equities**
   - Presence d'un sous-jacent physique, cout de portage, contraintes logistiques.
   - Le spot peut etre localement "deconnecte" de la finance pure (power/gas).
   - Les stocks et la capacite physique pilotent fortement les prix.

2. **Pourquoi le stockage est central**
   - C'est un amortisseur intertemporel (acheter bas, vendre haut).
   - Faibles stocks => convenience yield eleve => backwardation probable.
   - Le stockage donne de l'optionnalite (timing spreads).

3. **Pourquoi la mean reversion est naturelle**
   - Prix eleves attirent offre/frein de demande.
   - Prix bas font l'inverse.
   - Sur power, mean reversion existe mais avec pics brutaux superposes.

4. **Pourquoi la courbe forward contient de l'info sur inventaire**
   - Slope de courbe = signal economique sur rarete relative present/futur.
   - Backwardation persistante = rarete immediate / valeur de detenir le physique.

5. **Fondamental vs "machinerie technique"**
   - Fondamental: no-arbitrage, P vs Q, role de l'inventaire, nature optionnelle des actifs physiques.
   - Technique: choix numerique (LSMC, quantification, schema MC), details de discretisation.

---

# PARTIE 2 - CORRECTION DETAILLEE DES 3 ANNALES

---

## ANNALE 2023

## Question 1 (pic spot electricite 4 avril 2022)

### Q1.1 - Briques de chaine mentionnees

**Enonce reformule**: Identifier actifs physiques, flexibilites reseau, mecanismes de marche cites dans l'analyse CRE.

**Principe mobilise**: lecture structurelle du systeme electrique (offre, reseau, marche).

**Reponse**  
- **Actifs physiques de production**: nucleaire (indisponibilite Dampierre 1), eolien, cogen.  
- **Flexibilites transport/systeme**: importations transfrontieres (Allemagne/Belgique), mecanismes d'effacement, disponibilite du parc.  
- **Mecanismes de marche/regulation**: enchere day-ahead, mecanisme de capacite, tarifs TEMPO, appels d'offres effacement.

### Q1.2 - Position dans le merit order

- ENR variables (eolien/solaire) et hydraulique fil de l'eau: cout marginal faible.  
- Nucleaire: cout variable faible a modere, mais contraintes de disponibilite/flexibilite.  
- Charbon/CCGT/fioul/OCGT: couts marginaux croissants (et CO2).  
- En pointe/extreme rarete: moyens tres chers + valeur de securite d'approvisionnement.

### Q1.3 - Pourquoi ecart offre-demande ce jour-la

- Choc de demande: nuit tres froide => charge elevee.  
- Choc d'offre: nucleaire indisponible + eolien sous-estime + cogen plus faible.  
- Moins de flexibilites: imports reduits + dispositifs de pointe termines au 31 mars + maintenances.

### Q1.4 - Pourquoi pic de prix proche 3000 EUR/MWh

**Idee cle**: intersection offre-demande deplacee vers zone tres raide du merit order.  
- Demande vers la droite + offre disponible vers la gauche => prix d'equilibre explose.  
- Enchere day-ahead + prudence des acteurs (recherche de position longue) amplifient le prix.

---

## Question 2 (modele Clewlow-Strickland)

\[
\frac{dF_{t,T}}{F_{t,T}}=\sigma e^{-\theta(T-t)}dW_t^Q,\qquad S_t=F_{t,t}
\]

### Q2.1 - EDS du spot

**Theoreme/principe**: Ito sur \(\ln F_{t,T}\), puis \(T=t\), puis Ito sur \(S_t=e^{\ln S_t}\).

**Hypotheses**: \(F_{0,T}\) deterministe differentiable en \(T\), \(\sigma>0,\theta\ge0\), integrabilite.

**Rappel P vs Q (piege classique)**  
La dynamique donnee est sous \(Q\). Sous \(P\), on ecrit en general
\[
\frac{dF_{t,T}}{F_{t,T}}=\lambda_t(T)\sigma e^{-\theta(T-t)}dt+\sigma e^{-\theta(T-t)}dW_t^P,
\]
puis \(dW_t^Q=dW_t^P+\lambda_t(T)dt\) (Girsanov) redonne la forme driftless sous \(Q\).

1) Pour \(T\) fixe:
\[
d\ln F_{t,T}=-\frac12\sigma^2 e^{-2\theta(T-t)}dt+\sigma e^{-\theta(T-t)}dW_t^Q
\]
\[
\ln F_{t,T}=\ln F_{0,T}
-\frac{\sigma^2}{4\theta}\left(e^{-2\theta(T-t)}-e^{-2\theta T}\right)
+\sigma\int_0^t e^{-\theta(T-s)}dW_s^Q
\]

2) En posant \(T=t\):
\[
S_t=F_{0,t}\exp\!\left(
\sigma\int_0^t e^{-\theta(t-s)}dW_s^Q
-\frac{\sigma^2}{4\theta}(1-e^{-2\theta t})
\right)
\]

3) En definissant
\[
X_t=\sigma\int_0^t e^{-\theta(t-s)}dW_s^Q,\quad dX_t=-\theta X_tdt+\sigma dW_t^Q
\]
on obtient
\[
\frac{dS_t}{S_t}=\theta\big(\mu(t)-\ln S_t\big)dt+\sigma dW_t^Q
\]
avec
\[
\mu(t)=\ln F_{0,t}
+\frac1\theta\frac{d}{dt}\ln F_{0,t}
+\frac{\sigma^2}{4\theta}(1-e^{-2\theta t}).
\]

Donc \(\ln S_t\) suit un OU (mean reversion).

**Cas limite \(\theta=0\)** (important en copie):  
\[
\frac{dF_{t,T}}{F_{t,T}}=\sigma dW_t^Q,\qquad
F_{t,T}=F_{0,T}\exp\!\left(\sigma W_t^Q-\frac12\sigma^2 t\right),
\]
et
\[
S_t=F_{0,t}\exp\!\left(\sigma W_t^Q-\frac12\sigma^2 t\right).
\]

### Q2.2 - Prime
\[
\Pi=\mathbb E^Q\!\left[\int_{T_1}^{T_2}(S_t-K)^+dt\right]
\]

**Principe**: Fubini + formule Black (forward lognormal) date par date.

\[
\Pi=\int_{T_1}^{T_2} C(t,K)\,dt
\]
ou
\[
C(t,K)=\mathbb E^Q[(S_t-K)^+]
=F_{0,t}\Phi(d_1(t))-K\Phi(d_2(t))
\]
\[
v_t=\mathrm{Var}(\ln S_t)=\frac{\sigma^2}{2\theta}(1-e^{-2\theta t}),\quad
d_1(t)=\frac{\ln(F_{0,t}/K)+\frac12 v_t}{\sqrt{v_t}},\quad
d_2(t)=d_1(t)-\sqrt{v_t}.
\]

**Equivalent PDE (si demandee)**  
En posant \(C(t,s)\) le prix d'un call europeen de maturite \(u\), le generateur de \(S\) sous Q est
\[
\mathcal L_t f(s)=s\,\theta(\mu(t)-\ln s)\,\partial_s f+\frac12\sigma^2 s^2\partial_{ss}f.
\]
Alors
\[
\partial_t C+\mathcal L_t C=0,\qquad C(u,s)=(s-K)^+,
\]
et Feynman-Kac redonne la formule d'esperance ci-dessus.

### Q2.3 - Sens de variation en \(\theta\)

\[
v_t(\theta)=\frac{\sigma^2}{2\theta}(1-e^{-2\theta t})
\]
est decroissante en \(\theta\) (pour \(t>0\)).  
Or \(C(t,K)\) est croissante en variance (vega > 0).  
Donc \(\Pi\) **decroit** quand \(\theta\) augmente.

**Intuition**: plus de mean reversion => moins d'incertitude utile sur horizon \(t\).

### Q2.4 - Famille d'actifs physiques modelisee

Payoff \(\int (S_t-K)^+dt\): typique d'un actif flexible de production (peaker/CCGT), d'un tolling call, voire de certains contrats de capacite.

### Q2.5 - Strategie de couverture sur le marche a terme

**Principe**: decomposer en strip de calls a maturites \(u\in[T_1,T_2]\).  
Pour chaque \(u\), hedge delta via le forward \(F_{t,u}\):
\[
\Delta(t,u)=\frac{\partial C_u(t)}{\partial F_{t,u}}=\Phi(d_1(t,u)).
\]
En pratique: projection sur produits liquides (base/peak, mois/trimestre), rebalancement dynamique.

---

## Question 3 (option sur spread temporel gaz)

\[
V_0=\mathbb E^Q[(F_{T,T_1}-F_{T,T_2})^+]
\]

### Q3.1 - Lien avec valorisation d'un stockage gaz

Un stockage "achete" en periode basse (injection) et "vend" en periode haute (soutirage): c'est exactement une option sur spread temporel (calendar spread), sous contraintes d'inventaire/debit.

### Q3.2 - Formule type Margrabe (version vols deterministes)

Posons \(A_t=F_{t,T_1}\), \(B_t=F_{t,T_2}\).  
Sous Q:
\[
\frac{dA_t}{A_t}=\sigma_A(t)dW_t^Q,\quad \sigma_A(t)=\sigma e^{-\theta(T_1-t)}
\]
\[
\frac{dB_t}{B_t}=\sigma_B(t)dW_t^Q,\quad \sigma_B(t)=\sigma e^{-\theta(T_2-t)}.
\]

Alors
\[
V_0=A_0\Phi(d_1)-B_0\Phi(d_2),
\]
\[
d_1=\frac{\ln(A_0/B_0)+\frac12\Sigma^2}{\Sigma},\quad d_2=d_1-\Sigma,
\]
\[
\Sigma^2=\int_0^T\big(\sigma_A(s)-\sigma_B(s)\big)^2ds
=\sigma^2\int_0^T\left(e^{-\theta(T_1-s)}-e^{-\theta(T_2-s)}\right)^2ds.
\]

Forme explicite:
\[
\Sigma^2=\sigma^2\big(e^{-\theta T_1}-e^{-\theta T_2}\big)^2\frac{e^{2\theta T}-1}{2\theta}.
\]

**Hypotheses**: pas d'arbitrage, integrabilite, meme mesure de pricing \(Q\), vols deterministes, taux nul (ou deja actualise).

### Q3.3 - Pourquoi le modele est insuffisant pour un vrai stockage

1. Un seul facteur => structure de correlation de courbe trop pauvre.  
2. Pas d'etat inventaire explicite dans la dynamique de prix (donc pas de convenience yield endogene).  
3. Pas de sauts/spikes/regimes (crucial pour gaz/power).  
4. Valorise bien une option de spread simple, mais pas l'option composee multi-dates + contraintes techniques.

**Modele plus pertinent** (exemple):
- 2 facteurs minimum (court terme mean reverting + facteur long terme), saisonnalite explicite.
- Eventuellement convenience yield stochastique liee a l'inventaire (esprit Gibson-Schwartz).
- Puis resolution du probleme de stockage par programmation dynamique.

---

## ANNALE 2024

## Question 1 (swing / TOP)

### Q1.a - Prime generale

**Principe**: controle stochastique sous Q.

En discret:
\[
V_0(Q_{\min},Q_{\max})
=\sup_{q\in\mathcal A(Q_{\min},Q_{\max})}
\mathbb E^Q\!\left[\sum_{k=1}^n q_k(S_{t_k}-K)\right]
\]
avec
\[
q_{\min}\le q_k\le q_{\max},\qquad
Q_{\min}\le\sum_{k=1}^n q_k\le Q_{\max}.
\]

### Q1.b - Cas \(Q_{\min}=Tq_{\min},\,Q_{\max}=Tq_{\max}\)

Les contraintes globales ne lient plus (on est aux bornes extremes).  
Date par date:
\[
q_k^*=q_{\min}+(q_{\max}-q_{\min})\mathbf 1_{\{S_{t_k}>K\}}.
\]
Donc
\[
q_k^*(S_{t_k}-K)
=q_{\min}(S_{t_k}-K)+(q_{\max}-q_{\min})(S_{t_k}-K)^+.
\]
En sommant:
\[
V_0=
q_{\min}\sum_k(F_{0,t_k}-K)
+(q_{\max}-q_{\min})\sum_k C_0(t_k,K).
\]
=> **swap + strip de calls**.

### Q1.c - Decomposition swap + puts (parite call-put)

\[
C_0(t_k,K)-P_0(t_k,K)=F_{0,t_k}-K
\]
\[
V_0=
q_{\max}\sum_k(F_{0,t_k}-K)
+(q_{\max}-q_{\min})\sum_k P_0(t_k,K).
\]
=> **swap (volume \(q_{\max}\)) + strip de puts**.

### Q1.d - Couverture du swing

- Couvrir statiquement la composante lineaire (swap) par forwards strips.  
- Couvrir la composante optionnelle par options vanilles ou delta dynamique sur forwards.  
- Mettre a jour dynamiquement selon les contraintes restantes \((Q_{\min}^{rem},Q_{\max}^{rem})\).  
- Outil pratique: "shadow price" de la contrainte volumique pour piloter exercice/hedge.

### Q1.e - Deux methodes numeriques (cas general)

1. **Longstaff-Schwartz (LSMC)**: Monte Carlo + regression de la valeur de continuation.  
2. **Arbre de quantification** (Bardou-Bouthemy-Pages): discretisation optimale des etats + backward DP.

(Ces deux methodes sont explicitement dans le cours.)

---

## Question 2 (Clewlow-Strickland)

\[
\frac{dF_{t,T}}{F_{t,T}}=\sigma e^{-\theta(T-t)}dW_t,\quad \theta>0,\sigma>0
\]

### Q2.a - Solution explicite de \(F_{t,T}\) (T fixe)

\[
d\ln F_{t,T}
=-\frac12\sigma^2e^{-2\theta(T-t)}dt+\sigma e^{-\theta(T-t)}dW_t
\]
\[
F_{t,T}=F_{0,T}\exp\!\left(
\sigma\int_0^t e^{-\theta(T-s)}dW_s
-\frac{\sigma^2}{4\theta}\left(e^{-2\theta(T-t)}-e^{-2\theta T}\right)
\right).
\]

### Q2.b - Expression du spot \(S_t=F_{t,t}\)

\[
S_t=F_{0,t}\exp\!\left(
\sigma\int_0^t e^{-\theta(t-s)}dW_s
-\frac{\sigma^2}{4\theta}(1-e^{-2\theta t})
\right).
\]

### Q2.c - Forme demandee

Poser
\[
X_t=\sigma\int_0^t e^{-\theta(t-s)}dW_s
\]
donc
\[
S_t=F_{0,t}\exp\!\left(X_t-\frac{\sigma^2}{4\theta}(1-e^{-2\theta t})\right).
\]
Et \(X_t\) suit \(dX_t=-\theta X_tdt+\sigma dW_t\).

### Q2.d - Montrer
\[
\frac{dS_t}{S_t}=\theta\big(\mu(t)-\ln S_t\big)dt+\sigma dW_t
\]

Partant de
\[
\ln S_t=\ln F_{0,t}+X_t-\frac{\sigma^2}{4\theta}(1-e^{-2\theta t}),
\]
on obtient apres Ito:
\[
\mu(t)=\ln F_{0,t}
+\frac1\theta\frac{d}{dt}\ln F_{0,t}
+\frac{\sigma^2}{4\theta}(1-e^{-2\theta t}).
\]

### Q2.e - Commentaire pertinence / limites

**Pertinent**:
- Mean reversion du log-spot (realiste pour energies).  
- Positivite du prix spot.  
- Effet Samuelson sur forwards.

**Limites**:
- 1 facteur seulement (correlations de courbe trop rigides).  
- Pas de spikes/jumps/negative prices.  
- Volatilite constante, pas de regime.  
- Seasonalite seulement via \(F_{0,t}\), pas structurelle endogene.

---

## Question 3 (modele transforme et pics)

\[
\widetilde S_t=
\begin{cases}
f_\alpha(\ln S_t), & 1+\alpha\ln S_t>\varepsilon,\\
\varepsilon^{1/\alpha}, & 1+\alpha\ln S_t\le\varepsilon,
\end{cases}
\quad
f_\alpha(x)=(1+\alpha x)^{1/\alpha}.
\]

### Q3.a - Notion de merit order

Classement des unites de production par cout marginal croissant; le prix de marche est le cout marginal de l'unite qui equilibre offre et demande.

### Q3.b - Pourquoi des pics sur day-ahead power

- Demande elevee (froid/chaleur), indisponibilites, faible vent/soleil, congestions reseau.  
- En haut de merit order, courbe d'offre tres raide => faible choc quantite, enorme choc prix.

### Q3.c - Pourquoi \(\alpha<0\) aide a modeliser les pics

Quand \(\alpha<0\), \(f_\alpha\) explose quand \(1+\alpha\ln S_t\to0^+\).  
Donc une hausse moderee de \(\ln S_t\) proche de la zone critique se transforme en gros pic de \(\widetilde S_t\).  
La troncature \(\varepsilon\) stabilise numeriquement (cap de spike).

---

## ANNALE 2025

## Question 1 (prix negatifs electricite)

### Q1.a - Merit order et formation de prix negatifs

Prix negatifs possibles quand:
- Sur-offre dans heures creuses.  
- Parc peu flexible (nucleaire/CHP/must-run).  
- Producteurs ENR acceptent prix negatifs (subventions, contraintes d'arret/redemarrage, couts techniques).  
- Congestions/restrictions d'export.

### Q1.b - Pourquoi plus d'heures negatives (2016-2024)

- Forte hausse capacities eolien/solaire.  
- Croissance flexibilites plus lente (stockage, effacement, interconnexions).  
- Episodes de faible demande et surproduction locale plus frequents.  
- Regles de marche/incentives qui maintiennent production meme a prix negatif.

### Q1.c - Pourquoi differenciation entre pays

Depend de:
- Mix de production (part ENR variables, part base inflexible).  
- Flexibilite systeme (hydro, batteries, demand response).  
- Interconnexions transfrontalieres.  
- Politique de soutien ENR et regles de balancing.

---

## Question 2 (couverture lineaire d'un actif non flexible)

Donnees:
\[
\mathbb E[F_{t,T}]=F_{0,T},\qquad
F(t,T_1,T_2)=\frac1{T_2-T_1}\int_{T_1}^{T_2}F_{t,s}ds,
\quad S_t=F_{t,t}.
\]

### Q2.a - Strategie lineaire (rappel)

Vendre progressivement (de facon lineaire dans le temps) la production future sur des forwards strips \([T_1,T_2]\), plutot que tout en spot au fil de l'eau ou tout hedge en une fois a \(t=0\).

Soit \(w(t)\ge0,\int_0^{T_1}w(t)dt=1\).  
Prix de vente hedge par unite:
\[
H=\int_0^{T_1} w(t)\,F(t,T_1,T_2)\,dt.
\]

**Hypotheses**: volume physique non flexible et connu, pas de cout de transaction, marche forward suffisamment liquide.

### Q2.b - Esperance de gain: equivalence avec non-couvert spot

**Theoreme**: linearite de l'esperance + proprietes d'absence d'arbitrage donnees.

\[
\mathbb E[H]
=\int_0^{T_1}w(t)\,\mathbb E[F(t,T_1,T_2)]dt
=\int_0^{T_1}w(t)\,F(0,T_1,T_2)dt
=F(0,T_1,T_2).
\]

Sans couverture, prix moyen spot sur periode:
\[
A=\frac1{T_2-T_1}\int_{T_1}^{T_2}S_s\,ds
\]
\[
\mathbb E[A]
=\frac1{T_2-T_1}\int_{T_1}^{T_2}\mathbb E[S_s]ds
=\frac1{T_2-T_1}\int_{T_1}^{T_2}F_{0,s}ds
=F(0,T_1,T_2).
\]

Donc meme esperance (a volume donne).

### Q2.c - Comparaison des risques

- **Spot pur**: risque maximum (vol spot, spikes, shape risk).  
- **Couverture lineaire**: risque reduit (lissage temporel + verrouillage progressif du prix).  
- **Couverture statique totale t=0** (reference): risque prix quasi nul (hors volume/basis).

Risques residuels en couverture lineaire:
- risque volume (production reel vs profile hedge),  
- risque base/liquidite (produits de hedge imparfaits),  
- risque de timing d'execution.

---

## Question 3 (Bachelier pour option spread)

\[
dS_t^1=\mu S_t^1dt+\sigma_1 dW_t^1,\qquad
dS_t^2=\mu S_t^2dt+\sigma_2 dW_t^2,\qquad
d\langle W^1,W^2\rangle_t=\rho dt.
\]
\[
S_t=\alpha_2S_t^2-\alpha_1S_t^1.
\]

### Q3.a - Montrer \(dS_t=\mu S_tdt+\sigma dW_t\)

\[
dS_t=\alpha_2dS_t^2-\alpha_1dS_t^1
=\mu(\alpha_2S_t^2-\alpha_1S_t^1)dt
+\alpha_2\sigma_2dW_t^2-\alpha_1\sigma_1dW_t^1
\]
\[
=\mu S_tdt+\sigma dW_t
\]
avec
\[
\sigma^2=\alpha_1^2\sigma_1^2+\alpha_2^2\sigma_2^2-2\alpha_1\alpha_2\rho\sigma_1\sigma_2.
\]

### Q3.b - Loi de \(S_t\)

Solution EDS lineaire:
\[
S_t=S_0e^{\mu t}+\sigma\int_0^t e^{\mu(t-s)}dW_s.
\]
Donc \(S_t\) est gaussien:
\[
m_t=\mathbb E[S_t]=S_0e^{\mu t},
\]
\[
v_t=\mathrm{Var}(S_t)=
\begin{cases}
\sigma^2\dfrac{e^{2\mu t}-1}{2\mu}, & \mu\ne0,\\
\sigma^2 t, & \mu=0.
\end{cases}
\]

### Q3.c - Formule fermee de
\[
\mathbb E[(S_T^2-S_T^1-K)^+]
\]

Poser \(D_T=S_T^2-S_T^1\) (cas \(\alpha_1=\alpha_2=1\)).  
Alors \(D_T\sim\mathcal N(m_T,v_T)\), avec
\[
m_T=(S_0^2-S_0^1)e^{\mu T},
\]
\[
v_T=
\begin{cases}
(\sigma_1^2+\sigma_2^2-2\rho\sigma_1\sigma_2)\dfrac{e^{2\mu T}-1}{2\mu}, & \mu\ne0,\\
(\sigma_1^2+\sigma_2^2-2\rho\sigma_1\sigma_2)T, & \mu=0.
\end{cases}
\]

Formule Bachelier:
\[
V_0=(m_T-K)\Phi(d)+\sqrt{v_T}\,\varphi(d),\quad
d=\frac{m_T-K}{\sqrt{v_T}}.
\]
(Multiplier par \(e^{-rT}\) si actualisation explicite.)

### Q3.d - Avantages / inconvenients vs lognormal spread model

**Avantages**:
- Formule fermee simple.  
- Gere naturellement spreads negatifs.

**Inconvenients**:
- Queue gaussienne symetrique (peut etre peu realiste pour commodities).  
- Peut donner des niveaux tres negatifs en scenario extreme.  
- Moins adapte aux smiles et effets de niveau que modeles lognormaux/multi-facteurs.

---

# PARTIE 3 - "WHAT YOU MUST KNOW" MASTER SHEET

## A) Core definitions

1. Spot \(S_t\): prix livraison immediate/day-ahead.  
2. Forward \(F_{t,T}\): prix fixe a \(t\) pour livraison \(T\).  
3. Convenience yield \(y_t\): service de detention du physique.  
4. Storage cost \(u\): couts de portage/stockage.  
5. Risk premium \(\pi_{t,T}=\mathbb E_t^P[S_T]-F_{t,T}\).  
6. Backwardation/Contango: pente de courbe et interpretation inventaire.

## B) Core theorems

1. No-arbitrage forward pricing (cost-of-carry).  
2. Martingale property sous Q.  
3. Risk-neutral valuation:
   \[
   V_t=\mathbb E_t^Q[\text{payoff actualise}]
   \]
4. Feynman-Kac (esperance <-> PDE).  
5. Affine transform formula (si processus affine).

## C) Structural methods

1. Changement de mesure P -> Q (Girsanov).  
2. Deriver courbe forward a partir d'un spot model, et inversement.  
3. Resoudre modeles OU / exp-OU (integrale stochastique lineaire).  
4. Gerer modeles 2 facteurs (court terme MR + long terme).  
5. Stockage/swing: etat + controle + DP backward.

## D) Typical exam patterns

1. Deriver \(F_{t,T}\) depuis une EDS.  
2. Deriver spot \(S_t=F_{t,t}\) et montrer structure affine/log-OU.  
3. Calculer expectation d'integrale OU.  
4. Pricing spread (Margrabe/Bachelier).  
5. Interpretation economique des parametres (\(\theta,\sigma,\rho,\alpha\)).  
6. Comparer contango/backwardation et lire signal inventaire.

## E) What almost always gets tested

1. Mean reversion.  
2. Difference P vs Q.  
3. Formule de courbe forward/no-arbitrage.  
4. Optionnalite des actifs physiques (stockage, centrale, swing).  
5. Couverture (statique vs dynamique) et risque residuel.

## F) What to write to get full points

1. Toujours preciser la mesure (P ou Q).  
2. Justifier explicitement la propriete martingale sous Q.  
3. Separer "intuition eco" et "derivation math".  
4. Si PDE: ecrire d'abord le generateur, puis PDE, puis Feynman-Kac.  
5. Enoncer hypotheses: adaptabilite, integrabilite, regularite, absence d'arbitrage.  
6. Citer le resultat general (OU, Margrabe, parite call-put, etc.) avant application.

---

# PARTIE 4 - TOOL RECALL TABLE (ALL EXERCISES)

| Exercise | Tool Used | Why Needed | Underlying Theorem | Type of Problem |
|---|---|---|---|---|
| 2023-Q1 | Merit order + system analysis | Explain price spike event | Power market microstructure | Economic interpretation |
| 2023-Q2.1 | Ito on log-forward, exp-OU mapping | Derive spot SDE from forward model | Ito formula + linear SDE solution | Spot dynamics |
| 2023-Q2.2 | Lognormal call formula + Fubini | Price strip \(\int (S_t-K)^+dt\) | Risk-neutral expectation | Option pricing |
| 2023-Q2.3 | Vega sign + variance monotonicity in \(\theta\) | Comparative statics | Convex order / Black vega > 0 | Parameter interpretation |
| 2023-Q2.4 | Physical-option analogy | Map payoff to asset family | Real options intuition | Asset interpretation |
| 2023-Q2.5 | Delta hedge on forward strip | Replicate/manage option risk | Self-financing hedge under Q | Hedging |
| 2023-Q3.1 | Time-spread interpretation | Value storage intuition | Intertemporal arbitrage logic | Storage economics |
| 2023-Q3.2 | Margrabe with deterministic vols | Closed form spread option | Exchange option theorem | Spread pricing |
| 2023-Q3.3 | Model risk analysis | Identify insufficiencies | Reduced-form vs structural frameworks | Model critique |
| 2024-Q1.a | Stochastic control formulation | Define swing premium | Dynamic programming principle | Swing pricing |
| 2024-Q1.b | Algebraic payoff decomposition | Swap + strip of calls | Pointwise optimization | Contract decomposition |
| 2024-Q1.c | Call-put parity | Swap + strip of puts | No-arbitrage parity | Contract decomposition |
| 2024-Q1.d | Static + dynamic hedge mix | Hedge swing value | Delta hedging + control updates | Hedging |
| 2024-Q1.e | LSMC / quantization tree | Numerical valuation in general case | Regression MC / quantization convergence | Numerical methods |
| 2024-Q2.a | Ito integration | Explicit \(F_{t,T}\) | Ito + stochastic exponential | Forward dynamics |
| 2024-Q2.b-c | Evaluate at \(T=t\), define OU factor | Spot closed form | Linear Gaussian process | Spot dynamics |
| 2024-Q2.d | Ito on \(S_t=e^{Y_t}\) | Mean-reverting log-spot SDE | Ito for exponential semimartingale | Spot dynamics |
| 2024-Q2.e | Stylized facts matching | Assess realism of model | Samuelson effect + model diagnostics | Model assessment |
| 2024-Q3.a-b | Merit order + scarcity economics | Explain spikes | Structural market logic | Economic interpretation |
| 2024-Q3.c | Nonlinear transform \(f_\alpha\) | Generate spike tails | Tail amplification mapping | Spike modeling |
| 2025-Q1 | Merit order + policy/regulation | Explain negative prices | Power market equilibrium | Economic interpretation |
| 2025-Q2.a | Linear hedge setup | Define hedging rule | Forward strip construction | Hedging |
| 2025-Q2.b | Expectation under no-arbitrage constraints | Show equal expected gain | Martingale expectation + linearity | Pricing/hedging |
| 2025-Q2.c | Variance comparison | Compare risk profiles | Samuelson + diversification in execution time | Risk management |
| 2025-Q3.a | Brownian aggregation | Reduce to 1D Gaussian spread | Levy characterization | SDE reduction |
| 2025-Q3.b | Linear SDE explicit solution | Mean/variance of spread | Variation of constants | Distribution derivation |
| 2025-Q3.c | Bachelier formula | Closed form option value | Gaussian call expectation | Option pricing |
| 2025-Q3.d | Model comparison | Discuss pros/cons vs lognormal | Modeling assumptions analysis | Model critique |

---

## Mini checklist de revision finale (30 secondes avant examen)

1. Ai-je precise P ou Q a chaque etape ?  
2. Ai-je justifie l'absence d'arbitrage / martingale ?  
3. Ai-je donne la formule generale avant de remplacer les parametres ?  
4. Ai-je explique l'intuition eco (inventaire, rarete, merit order) ?  
5. Ai-je distingue clairement ce qui est "modele" vs "realite physique" ?

