---
layout: page
title: Resume
permalink: /resume/
---

<p><a href="/resume.html">Open full page</a></p>

<iframe id="resume-frame" src="/resume.html" style="width:100%; height:1100px; border:1px solid #e8e8e8;" title="Resume"></iframe>

<script>
  // Match the frame's height to the resume so it doesn't scroll inside the page
  (function () {
    var frame = document.getElementById('resume-frame');
    function fit() {
      var doc = frame.contentDocument;
      if (doc && doc.querySelector('.page')) {
        frame.style.height = Math.ceil(doc.querySelector('.page').getBoundingClientRect().height) + 2 + 'px';
      }
    }
    function start() {
      fit();
      var doc = frame.contentDocument;
      if (doc && doc.fonts) doc.fonts.ready.then(fit);
    }
    frame.addEventListener('load', start);
    window.addEventListener('resize', fit);
    start();
  })();
</script>
