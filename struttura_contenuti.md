{
  "name": "fisica-campo-elettrico-cap15",
  "version": "1.0.0",
  "description": "Materiali didattici per il Capitolo 15 – Il Campo Elettrico (Il Nuovo Amaldi per i Licei Scientifici Blu, Vol. 2) – Quarta Liceo Scientifico",
  "scripts": {
    "build:presentazione": "node src/presentazione.js",
    "build:flashcard": "node src/flashcard.js",
    "build": "npm run build:presentazione && npm run build:flashcard"
  },
  "keywords": [
    "fisica",
    "campo-elettrico",
    "liceo-scientifico",
    "amaldi",
    "powerpoint",
    "flashcard",
    "didattica"
  ],
  "author": "",
  "license": "CC-BY-NC-SA-4.0",
  "dependencies": {
    "pptxgenjs": "^4.0.0"
  }
}
