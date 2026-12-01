# Doc-Master
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Doc-Master | Documents & PDFs</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #f4f7fb;
      color: #1e293b;
    }

    /* Header */
    header {
      background: linear-gradient(135deg, #2563eb, #4f46e5);
      color: white;
      padding: 28px 20px 45px;
      text-align: center;
    }

    header h1 {
      font-size: 38px;
      margin-bottom: 8px;
    }

    header p {
      font-size: 16px;
      opacity: 0.95;
    }

    /* Search */
    .search-area {
      max-width: 850px;
      margin: -25px auto 30px;
      padding: 0 20px;
    }

    .search-box {
      display: flex;
      background: white;
      border-radius: 14px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.12);
      overflow: hidden;
    }

    .search-box input {
      flex: 1;
      border: none;
      outline: none;
      padding: 18px;
      font-size: 16px;
    }

    .search-box button {
      border: none;
      background: #2563eb;
      color: white;
      padding: 0 28px;
      font-size: 16px;
      cursor: pointer;
    }

    .search-box button:hover {
      background: #1d4ed8;
    }

    /* Container */
    .container {
      max-width: 1100px;
      margin: auto;
      padding: 0 20px 50px;
    }

    /* Categories */
    .categories {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 30px;
    }

    .category {
      border: none;
      background: white;
      color: #334155;
      padding: 10px 18px;
      border-radius: 30px;
      cursor: pointer;
      box-shadow: 0 3px 10px rgba(0,0,0,0.07);
    }

    .category:hover,
    .category.active {
      background: #2563eb;
      color: white;
    }

    /* Section title */
    .section-title {
      margin-bottom: 18px;
      font-size: 24px;
    }

    /* Documents */
    .documents {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }

    .document {
      background: white;
      border-radius: 15px;
      padding: 22px;
      box-shadow: 0 5px 18px rgba(0,0,0,0.07);
      transition: 0.25s;
    }

    .document:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 28px rgba(0,0,0,0.12);
    }

    .pdf-icon {
      width: 52px;
      height: 52px;
      background: #fee2e2;
      color: #dc2626;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      margin-bottom: 15px;
    }

    .document h3 {
      margin-bottom: 8px;
      font-size: 18px;
    }

    .document p {
      color: #64748b;
      font-size: 14px;
      margin-bottom: 18px;
      line-height: 1.5;
    }

    .buttons {
      display: flex;
      gap: 10px;
    }

    .btn {
      text-decoration: none;
      border-radius: 8px;
      padding: 10px 15px;
      font-size: 14px;
      display: inline-block;
    }

    .view {
      background: #e0e7ff;
      color: #3730a3;
    }

    .download {
      background: #2563eb;
      color: white;
    }

    .download:hover {
      background: #1d4ed8;
    }

    /* No result */
    #noResult {
      display: none;
      text-align: center;
      padding: 35px;
      color: #64748b;
    }

    /* Footer */
    footer {
      background: #0f172a;
      color: #cbd5e1;
      text-align: center;
      padding: 25px;
      margin-top: 30px;
    }

    footer strong {
      color: white;
    }

    /* Mobile */
    @media (max-width: 600px) {
      header h1 {
        font-size: 30px;
      }

      .search-box {
        flex-direction: column;
      }

      .search-box button {
        padding: 14px;
      }

      .documents {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>

<header>
  <h1>📚 Doc-Master</h1>
  <p>Your place for important documents, notes & PDFs</p>
</header>

<div class="search-area">
  <div class="search-box">
    <input
      type="text"
      id="searchInput"
      placeholder="🔍 Search documents..."
      onkeyup="searchDocuments()"
    >
    <button onclick="searchDocuments()">Search</button>
  </div>
</div>

<main class="container">

  <div class="categories">
    <button class="category active" onclick="filterCategory('all', this)">
      All
    </button>

    <button class="category" onclick="filterCategory('study', this)">
      📖 Study
    </button>

    <button class="category" onclick="filterCategory('banking', this)">
      🏦 Banking
    </button>

    <button class="category" onclick="filterCategory('notes', this)">
      📝 Notes
    </button>

    <button class="category" onclick="filterCategory('other', this)">
      📁 Other
    </button>
  </div>

  <h2 class="section-title">📄 Documents</h2>

  <div class="documents" id="documentList">

    <!-- Document 1 -->
    <div class="document" data-category="study">
      <div class="pdf-icon">PDF</div>

      <h3>Study Notes</h3>

      <p>
        Important study notes and educational materials.
      </p>

      <div class="buttons">
        <a href="documents/study-notes.pdf"
           target="_blank"
           class="btn view">
          👁 View
        </a>

        <a href="documents/study-notes.pdf"
           download
           class="btn download">
          ⬇ Download
        </a>
      </div>
    </div>


    <!-- Document 2 -->
    <div class="document" data-category="banking">
      <div class="pdf-icon">PDF</div>

      <h3>Banking Exam Notes</h3>

      <p>
        Banking exam preparation notes and important materials.
      </p>

      <div class="buttons">
        <a href="documents/banking-notes.pdf"
           target="_blank"
           class="btn view">
          👁 View
        </a>

        <a href="documents/banking-notes.pdf"
           download
           class="btn download">
          ⬇ Download
        </a>
      </div>
    </div>


    <!-- Document 3 -->
    <div class="document" data-category="notes">
      <div class="pdf-icon">PDF</div>

      <h3>Important Notes</h3>

      <p>
        Important notes and reference documents.
      </p>

      <div class="buttons">
        <a href="documents/important-notes.pdf"
           target="_blank"
           class="btn view">
          👁 View
        </a>

        <a href="documents/important-notes.pdf"
           download
           class="btn download">
          ⬇ Download
        </a>
      </div>
    </div>


    <!-- Document 4 -->
    <div class="document" data-category="other">
      <div class="pdf-icon">PDF</div>

      <h3>Reference PDF</h3>

      <p>
        Useful reference documents and study resources.
      </p>

      <div class="buttons">
        <a href="documents/reference.pdf"
           target="_blank"
           class="btn view">
          👁 View
        </a>

        <a href="documents/reference.pdf"
           download
           class="btn download">
          ⬇ Download
        </a>
      </div>
    </div>

  </div>

  <div id="noResult">
    <h3>😕 No documents found</h3>
    <p>Try another search term.</p>
  </div>

</main>

<footer>
  <p>
    © 2026 <strong>Doc-Master</strong> — All Rights Reserved
  </p>
</footer>


<script>

function searchDocuments() {

  const input =
    document.getElementById("searchInput")
      .value.toLowerCase();

  const documents =
    document.querySelectorAll(".document");

  let found = 0;

  documents.forEach(function(doc) {

    const text =
      doc.innerText.toLowerCase();

    if (text.includes(input)) {
      doc.style.display = "";
      found++;
    } else {
      doc.style.display = "none";
    }

  });

  document.getElementById("noResult").style.display =
    found === 0 ? "block" : "none";
}


function filterCategory(category, button) {

  const documents =
    document.querySelectorAll(".document");

  const buttons =
    document.querySelectorAll(".category");

  buttons.forEach(function(btn) {
    btn.classList.remove("active");
  });

  button.classList.add("active");

  let found = 0;

  documents.forEach(function(doc) {

    if (
      category === "all" ||
      doc.dataset.category === category
    ) {
      doc.style.display = "";
      found++;
    } else {
      doc.style.display = "none";
    }

  });

  document.getElementById("noResult").style.display =
    found === 0 ? "block" : "none";
}

</script>

</body>
</html>
