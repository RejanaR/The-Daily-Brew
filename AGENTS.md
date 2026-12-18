# AGENTS.md

## 1. Project Context

The Daily Brew është një coffee shop imagjinar që ofron kafe cilësore, pije të ndryshme dhe ëmbëlsira. Qëllimi i website-it është të prezantojë kafenenë, produktet dhe shërbimet e saj. Website-i u drejtohet personave që pëlqejnë kafenë dhe dëshirojnë të njihen me ofertën e kafenesë.

## 2. Technology Stack

- HTML5 semantik
- CSS3 (pa framework)
- JavaScript vetëm kur duhet

## 3. Documentation

- docs/requirements.md – çfarë ndërtojmë
- docs/structure.md – si e organizojmë
- docs/plan.md – në çfarë renditje
- docs/testing.md – si e testojmë

Lexoji këto para çdo detyre.

## 4. Coding Standards

- HTML semantik (header, nav, main, section, footer)
- Ngjyrat dhe hapësirat si variabla në :root
- Klasa të ripërdorshme (.btn, .card, .section)
- Mobile-first; çdo imazh ka alt

## 5. Development Workflow

- Puno vetëm në fazën që të kërkohet nga plan.md
- Shpjego ndryshimet para se t'i aplikosh
- Një commit pas çdo faze

## 6. Testing Rules

- Kontrollo në 375px, 768px dhe 1280px
- Mos deklaro test të kaluar pa e kontrolluar

## 7. Restrictions

- Mos shpik të dhëna (telefon, adresë, çmime): përdor [placeholder]
- Mos fshi file dhe mos instalo paketa pa leje
- Mos shto fjalëkalime ose API keys