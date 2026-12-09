# level0: рендер ролика через GitHub Actions

Озвучка и постановка лежат в `clips/level0`. Движок: CocajolaOffical/town-story-engine (закреплён по коммиту).
Воркфлоу `.github/workflows/render.yml`: 12 параллельных джобов рисуют сцены в Blender 5.3.1 (1080x1920),
затем джоб `assemble` накладывает цвет, субтитры, звук и собирает `out.mp4` (артефакт `level0-video`).
