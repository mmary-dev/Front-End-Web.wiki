<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>JS Way Exercise</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    button { margin: 5px; }
    .result { margin-top: 10px; padding: 5px; border: 1px solid #ccc; }
  </style>
</head>
<body>

  <!-- 10 paragraph tags, noting some inside divs -->
  <div id="firstDiv">
    <p>Paragraph 1</p>
    <p>Paragraph 2</p>
    <p>Paragraph 3</p>
  </div>

  <div id="secondDiv">
    <p>Paragraph 4</p>
    <p>Paragraph 5</p>
    <p>Paragraph 6</p>
    <p>Paragraph 7</p>
  </div>

  <p>Paragraph 8</p>
  <p>Paragraph 9</p>
  <p>Paragraph 10</p>

  <!-- Buttons -->
  <button onclick="countAllParagraphs()">Count all paragraphs</button>
  <button onclick="countFirstDiv()">Count elements in first ID</button>
  <button onclick="countSecondDiv()">Count elements in second ID</button>

  <!-- Empty divs to display results -->
  <div id="result1" class="result"></div>
  <div id="result2" class="result"></div>
  <div id="result3" class="result"></div>

  <!-- JavaScript -->
  <script>
    // Function 1: Count all <p> tags
    function countAllParagraphs() {
      const paragraphs = document.getElementsByTagName('p');
      document.getElementById('result1').textContent = 
        `There are ${paragraphs.length} paragraph tags on this page.`;
    }

    // Function 2: Count elements inside first ID
    function countFirstDiv() {
      const firstDiv = document.getElementById('firstDiv');
      document.getElementById('result2').textContent = 
        `There are ${firstDiv.children.length} elements inside #firstDiv.`;
    }

    // Function 3: Count elements inside second ID
    function countSecondDiv() {
      const secondDiv = document.getElementById('secondDiv');
      document.getElementById('result3').textContent = 
        `There are ${secondDiv.children.length} elements inside #secondDiv.`;
    }
  </script>

</body>
</html>
