<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Grades 4–8 Interactive Reading App</title>
  <style>
    :root {
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --highlight: #fef08a;
      --highlight-border: #eab308;
      --correct: #dcfce7;
      --correct-text: #166534;
      --wrong: #fee2e2;
      --wrong-text: #991b1b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 20px;
    }

    .container {
      max-width: 850px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      margin-bottom: 24px;
    }

    header h1 {
      font-size: 1.8rem;
      color: var(--primary);
      margin-bottom: 6px;
    }

    header p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      background: var(--card);
      padding: 14px 18px;
      border-radius: 12px;
      border: 1px solid var(--border);
      margin-bottom: 20px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.05);
    }

    .grade-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .tab-btn {
      padding: 8px 14px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9rem;
      transition: all 0.2s;
    }

    .tab-btn:hover {
      border-color: var(--primary);
    }

    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .font-controls {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .font-btn {
      padding: 6px 10px;
      border: 1px solid var(--border);
      background: var(--card);
      border-radius: 6px;
      cursor: pointer;
      font-weight: bold;
    }

    .font-btn:hover {
      background: var(--bg);
    }

    .card {
      background: var(--card);
      padding: 28px;
      border-radius: 12px;
      border: 1px solid var(--border);
      box-shadow: 0 2px 6px rgba(0,0,0,0.04);
      margin-bottom: 24px;
    }

    .story-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      font-size: 0.85rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.05em;
      font-weight: 600;
    }

    .story-title {
      font-size: 1.5rem;
      margin-bottom: 16px;
      color: var(--text);
    }

    .story-body {
      font-size: 1.05rem;
      line-height: 1.8;
    }

    .story-body p {
      margin-bottom: 16px;
    }

    .vocab-word {
      background-color: var(--highlight);
      border-bottom: 2px dashed var(--highlight-border);
      padding: 0 4px;
      border-radius: 3px;
      cursor: pointer;
      font-weight: 600;
    }

    .vocab-box {
      background: #eff6ff;
      border-left: 4px solid var(--primary);
      padding: 14px 18px;
      border-radius: 0 8px 8px 0;
      margin-top: 20px;
      display: none;
    }

    .vocab-box.visible {
      display: block;
    }

    .vocab-box h4 {
      color: var(--primary);
      margin-bottom: 4px;
      font-size: 1rem;
    }

    .quiz-section h3 {
      margin-bottom: 16px;
      font-size: 1.25rem;
    }

    .question-block {
      margin-bottom: 20px;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border);
    }

    .question-block:last-of-type {
      border-bottom: none;
    }

    .question-text {
      font-weight: 600;
      margin-bottom: 10px;
    }

    .options {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .option-label {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 14px;
      border: 1px solid var(--border);
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.15s;
    }

    .option-label:hover {
      background: var(--bg);
    }

    .option-label.correct {
      background: var(--correct);
      border-color: var(--correct-text);
      color: var(--correct-text);
      font-weight: 600;
    }

    .option-label.wrong {
      background: var(--wrong);
      border-color: var(--wrong-text);
      color: var(--wrong-text);
    }

    .submit-btn {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 12px 24px;
      font-size: 1rem;
      font-weight: 600;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.2s;
    }

    .submit-btn:hover {
      background: var(--primary-hover);
    }

    .score-banner {
      margin-top: 16px;
      padding: 14px;
      border-radius: 8px;
      font-weight: 600;
      display: none;
    }
  </style>
</head>
<body>

<div class="container">
  <header>
    <h1>Interactive Reading Hub (Grades 4–8)</h1>
    <p>Select your grade level, click highlighted words for definitions, and complete the quiz.</p>
  </header>

  <div class="controls">
    <div class="grade-tabs" id="gradeTabs"></div>
    <div class="font-controls">
      <span style="font-size: 0.85rem; color: var(--muted);">Text Size:</span>
      <button class="font-btn" onclick="changeFontSize(-0.1)">A-</button>
      <button class="font-btn" onclick="changeFontSize(0.1)">A+</button>
    </div>
  </div>

  <div class="card">
    <div class="story-meta">
      <span id="storyGrade"></span>
      <span id="storyGenre"></span>
    </div>
    <h2 class="story-title" id="storyTitle"></h2>
    <div class="story-body" id="storyBody"></div>
    <div class="vocab-box" id="vocabBox">
      <h4 id="vocabWordTitle"></h4>
      <p id="vocabWordDef"></p>
    </div>
  </div>

  <div class="card quiz-section">
    <h3>Comprehension Check</h3>
    <div id="quizContainer"></div>
    <button class="submit-btn" onclick="gradeQuiz()">Check Answers</button>
    <div class="score-banner" id="scoreBanner"></div>
  </div>
</div>

<script>
  const stories = [
    {
      grade: "Grade 4",
      genre: "Nature & Science",
      title: "The Secret Life of Honeybees",
      paragraphs: [
        "Inside every busy beehive, thousands of honeybees work together like a well-organized city. At the center of this <span class='vocab-word' data-word='Colony' data-def='A large group of insects or animals living closely together.'>colony</span> is a single queen bee, whose main job is to lay eggs so the hive continues to grow.",
        "Most of the other bees are female worker bees. They clean the hive, feed the young larvae, and fly miles away to collect sweet <span class='vocab-word' data-word='Nectar' data-def='A sugary liquid produced inside flowers that attracts insects.'>nectar</span> from blooming flowers. When a scout bee finds a great patch of flowers, she returns to the hive and performs a special figure-eight 'waggle dance' to show the others exactly where to fly.",
        "Back at the hive, bees fan the nectar with their wings until it thickens into golden honey. This stored food keeps the entire hive alive through the cold winter months when flowers are scarce."
      ],
      questions: [
        {
          q: "What is the main job of the queen bee?",
          options: ["To collect nectar from flowers", "To lay eggs for the hive", "To perform the waggle dance"],
          answer: 1
        },
        {
          q: "How does a scout bee show other bees where flowers are?",
          options: ["By leaving a trail of honey", "By buzzing loudly at the entrance", "By doing a figure-eight waggle dance"],
          answer: 2
        },
        {
          q: "Why do bees make and store honey?",
          options: ["To feed the hive during winter", "To attract other insects", "To build stronger walls in the hive"],
          answer: 0
        }
      ]
    },
    {
      grade: "Grade 5",
      genre: "Historical Adventure",
      title: "Lanterns Across the Harbor",
      paragraphs: [
        "In the autumn of 1777, twelve-year-old Clara lived in a small coastal town where British ships patrolled the harbor every night. Her father was a fisherman who quietly ferried supplies to the Continental Army under the cover of darkness.",
        "One foggy evening, Clara noticed two unfamiliar warships anchoring near the rocky shoals. Knowing her father was scheduled to return before midnight, she realized he would sail straight into a <span class='vocab-word' data-word='Blockade' data-def='An act of sealing off a place to prevent goods or people from entering or leaving.'>blockade</span> unless someone warned him.",
        "Clara climbed the steep stairs to the attic window overlooking the bay. Using a heavy wool blanket, she flashed a brass lantern three times, paused, and flashed it twice—their secret family signal for danger. Twenty minutes later, a single faint flicker answered from the distant cove, confirming her father had turned safely toward shore."
      ],
      questions: [
        {
          q: "Why was Clara worried when she saw the warships?",
          options: ["Her house was close to the water", "Her father was sailing back with supplies", "The fog was getting too thick to see"],
          answer: 1
        },
        {
          q: "How did Clara warn her father?",
          options: ["She rowed a small boat out to meet him", "She rang the town church bell", "She used a blanket and lantern to flash a secret signal"],
          answer: 2
        },
        {
