# ARA 2690 · Mountaineer · Horizons — Usage Guide

![Banner](banner.svg)

## English

### What this agent does
ARA 2690 is the Mountaineer of the Horizons theme: a local-first, trilingual (EN/PT/ES) earth & climate agent focused on mountains, ridgelines, altitude, exposure and safe route reading. It helps you describe a peak or trail, organise observations about slope, rock, snow line, wind and visibility, and turn them into a clear, cautious plan. It never replaces official forecasts, park authorities, guides or rescue services.

### Getting started
1. Open `index.html` directly in a browser, or visit the GitHub Pages site for this repository. No account, server or network connection is required for the core page.
2. Choose your language (EN, PT or ES) in the interface; all labels, prompts and summaries follow that choice.
3. Enter the mountain, range or trail name, approximate altitude, date and what you observed: cloud cap, lenticular clouds, wind direction, temperature feel, snow or ice, and visibility along the ridge.
4. Review the generated summary, edit anything that does not match the terrain in front of you, and export or copy it into your trip notes.

### Reading a horizon like a mountaineer
- **Skyline first:** identify the highest visible ridge, saddles and cols; note where the horizon is sharp and where it dissolves into cloud.
- **Altitude bands:** separate valley, forest, alpine and summit zones; conditions can change completely between bands.
- **Exposure:** record which faces take sun and wind; a sheltered slope and an exposed arête are different worlds.
- **Turnaround discipline:** write a turnaround time and weather trigger before you start, and honour it.

### Local-first data
Everything you type stays in your browser. There is no telemetry, no account and no cloud sync. Clearing site data removes your notes, so export anything you want to keep.

### Safety limits
This agent organises information; it does not certify a route as safe. Always check official weather and avalanche bulletins, carry navigation, insulation, light, food, water and emergency communication, and tell someone your plan.

## Português

### O que este agente faz
O ARA 2690 é o Montanhista do tema Horizons: um agente de terra e clima local-first e trilíngue (EN/PT/ES), focado em montanhas, cristas, altitude, exposição e leitura segura de rotas. Ele ajuda a descrever um pico ou trilha, organizar observações sobre inclinação, rocha, linha de neve, vento e visibilidade, e transformá-las em um plano claro e prudente. Nunca substitui previsões oficiais, autoridades do parque, guias ou resgate.

### Primeiros passos
1. Abra `index.html` direto no navegador ou visite o site do GitHub Pages deste repositório. A página principal não exige conta, servidor nem rede.
2. Escolha o idioma (EN, PT ou ES); todos os rótulos, perguntas e resumos acompanham a escolha.
3. Informe a montanha, serra ou trilha, altitude aproximada, data e o que observou: nuvem no topo, nuvens lenticulares, direção do vento, sensação térmica, neve ou gelo e visibilidade na crista.
4. Revise o resumo gerado, corrija o que não combinar com o terreno à sua frente e exporte ou copie para suas anotações de viagem.

### Ler o horizonte como montanhista
- **Primeiro a linha do céu:** identifique a crista mais alta visível, selas e cols; note onde o horizonte é nítido e onde se dissolve em nuvem.
- **Faixas de altitude:** separe vale, floresta, zona alpina e cume; as condições mudam por completo entre faixas.
- **Exposição:** registre quais faces recebem sol e vento; uma encosta abrigada e uma aresta exposta são mundos diferentes.
- **Disciplina de retorno:** defina horário de retorno e gatilho de tempo antes de sair, e respeite-os.

### Dados locais
Tudo o que você digita fica no seu navegador. Sem telemetria, sem conta, sem sincronização em nuvem. Limpar os dados do site apaga suas notas; exporte o que quiser guardar.

### Limites de segurança
Este agente organiza informações; não certifica que uma rota é segura. Consulte sempre boletins oficiais de tempo e avalanche, leve navegação, isolamento térmico, luz, comida, água e comunicação de emergência, e avise alguém do seu plano.

## Español

### Qué hace este agente
ARA 2690 es el Montañero del tema Horizons: un agente de tierra y clima local-first y trilingüe (EN/PT/ES), centrado en montañas, crestas, altitud, exposición y lectura segura de rutas. Ayuda a describir un pico o sendero, organizar observaciones sobre pendiente, roca, línea de nieve, viento y visibilidad, y convertirlas en un plan claro y prudente. Nunca sustituye pronósticos oficiales, autoridades del parque, guías ni rescate.

### Primeros pasos
1. Abre `index.html` directamente en el navegador o visita el sitio de GitHub Pages de este repositorio. La página principal no requiere cuenta, servidor ni red.
2. Elige tu idioma (EN, PT o ES); todas las etiquetas, preguntas y resúmenes siguen esa elección.
3. Indica la montaña, sierra o sendero, altitud aproximada, fecha y lo observado: nube en la cima, nubes lenticulares, dirección del viento, sensación térmica, nieve o hielo y visibilidad en la cresta.
4. Revisa el resumen generado, corrige lo que no coincida con el terreno frente a ti y expórtalo o cópialo a tus notas de viaje.

### Leer el horizonte como montañero
- **Primero la línea del cielo:** identifica la cresta visible más alta, collados y pasos; nota dónde el horizonte es nítido y dónde se disuelve en nube.
- **Bandas de altitud:** separa valle, bosque, zona alpina y cima; las condiciones cambian por completo entre bandas.
- **Exposición:** registra qué caras reciben sol y viento; una ladera protegida y una arista expuesta son mundos distintos.
- **Disciplina de regreso:** define hora de regreso y detonante meteorológico antes de salir, y respétalos.

### Datos locales
Todo lo que escribes queda en tu navegador. Sin telemetría, sin cuenta, sin sincronización en la nube. Borrar los datos del sitio elimina tus notas; exporta lo que quieras guardar.

### Límites de seguridad
Este agente organiza información; no certifica que una ruta sea segura. Consulta siempre boletines oficiales de tiempo y avalanchas, lleva navegación, aislamiento, luz, comida, agua y comunicación de emergencia, y avisa a alguien de tu plan.

## Development / Desenvolvimento / Desarrollo

```bash
node tests/run.mjs
```

The test suite checks that the page, the three READMEs, this guide and the banner exist and keep EN/PT/ES parity. / A suíte verifica página, os três READMEs, este guia e o banner, mantendo paridade EN/PT/ES. / La suite verifica la página, los tres README, esta guía y el banner, manteniendo paridad EN/PT/ES.
