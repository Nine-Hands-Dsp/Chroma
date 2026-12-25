# Chroma - historique des modifications

## 2.4.1 (25 déc. 2026)
- Une taille de fenêtre changée à la main (menu Plugin Size ou coin tiré à la souris) vaut tant que la session est ouverte, même si la fenêtre est fermée puis rouverte. Elle n'est plus enregistrée : à la réouverture du projet, la fenêtre est à la taille par défaut.

## 2.4.0 (25 déc. 2026)
- La fenêtre s'ouvre tout de suite à la bonne taille : la taille par défaut choisie, jamais une autre avant.
- Une taille changée dans une fenêtre (menu Plugin Size ou coin tiré à la souris) est gardée, à la taille exacte, et enregistrée avec le projet.
- Default Size : une taille par défaut pour ce plugin (This Plugin) ou pour tous les plugins NINE HANDS | DSP (All My Plugins). Le dernier choix gagne : il s'applique à toutes les fenêtres, dans tous les projets.
- Un preset rappelé ou une annulation ne change jamais la taille d'une fenêtre.

## 2.3.1 (25 déc. 2026)
- Taille par défaut de la fenêtre : elle est gardée dans tous les cas (projet rouvert, chaîne ou preset rappelé), et les fenêtres déjà ouvertes la suivent.
- Menus communs avec une majuscule à chaque mot.

## 2.3.0 (25 déc. 2026)
- Capodastre : clic droit sur la barre d'accordage (ou menu général) > Capo, de « No Capo » à la case 7. Toutes les cordes de l'accordage montent d'autant ; « CAPO n » s'affiche dans la barre ; réglage enregistré avec le projet.
- MONO et STROBE : la note affichée ne saute plus d'une note à sa voisine quand la corde est réglée autour de -50 / +50 cents (elle change au-delà de 65 cents).
- Plugin contourné (bypass) par le DAW : le son passe tel quel et l'accordeur continue de mesurer.
- Référence A4 élargie : 415 à 466 Hz (au lieu de 430 à 450).
- Noms des réglages et des menus avec une majuscule à chaque mot (Mute Footswitch, Next Tuning, Plugin Size, Glow Intensity...).

## 2.2.2 (20 déc. 2026)
- Nom de fabricant « Nine Hands DSP » au lieu de « NINE HANDS | DSP » : REAPER range désormais le plugin dans le dossier « Nine Hands DSP » (il coupait l'ancien nom au « | » et affichait « NINE HANDS »). Les projets existants retrouvent le plugin normalement.

## 2.2.1 (30 nov. 2026)
- Clic droit dans les champs de texte : meme menu que les autres clics droits du plugin, meme taille de fenetre et de police (avant : menu JUCE agrandi par le zoom de l'interface ou sans le design du plugin).
- Taille de la fenetre : a chaque ouverture d'un projet, d'une chaine ou d'un preset, la fenetre s'ouvre a la taille par defaut choisie (clic droit > Plugin size > Default size). Une taille choisie pour une seule fenetre reste valable jusqu'a la fermeture de REAPER.

