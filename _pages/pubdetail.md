---
permalink: /pubdetail.html
title: "Publication Details"
excerpt: "Publication Details"
author_profile: true
---

{% for i in site.data.articles %}
  <div id="{{ i.ID }}" style="display:none;">
    <div>
	  {{ i.author }}:
	</div><div>
	  <b>{{ i.title }}</b>
	</div><div>
	  {% if i.ENTRYTYPE=="inproceedings" %}
	    In <i>{{i.booktitle}}</i>,
	  {% elsif i.ENTRYTYPE=="article" %}
	    <i>{{i.journal}}</i>, 
	    {% if i.volume %}vol. {{i.volume}},{% endif%}
	    {% if i.issue %}num. {{i.issue}},{% endif%}
	  {% elsif i.ENTRYTYPE=="book" %}
	    <i>{{i.publisher}}</i>, 
	  {% elsif i.ENTRYTYPE=="misc" %}
	    <img src="/images/arxiv.png" width=20>&nbsp;<a href="https://arxiv.org/abs/{{i.eprint}}">arxiv {{i.eprint}}</a>
	  {% endif %}
      {% if i.page %}pages {{i.page}},{% endif %}
	  {{ i.month }} {{ i.year }}{% if i.note %}, {{i.note}}{% endif %}.
	  {% if i.doi %}
	    <div><img src="/images/doi.png" width=20>&nbsp;<a href="https://doi.org/{{ i.doi }}">{{ i.doi }}</a></div>
	  {% endif %}
	</div><div>
	  &nbsp;
    </div><div id="abstract">
	  <table><tr><td>{{ i.abstract }}</td></tr></table>
    </div>
	<div>&nbsp;</div>
	<div>
	  <!--<button onclick="copyAbstractToClipboard()">Copy Abstract</button>-->
	  {% if i.url %}&nbsp;&nbsp;&nbsp; 
	    <img src="/images/pdf.png" width=20>&nbsp;<a href="/pdf/{{ i.ID }}.pdf">Download PDF</a>
	  {% endif %}
	  {% if i.youtube %}
	    &nbsp;&nbsp;&nbsp;<img src="/img/{{i.ID}}.jpg" width=50>
        <a href="https://www.youtube.com/embed/{{ i.youtube }}">Watch video</a>
	  {% endif %}
	</div>
	<div>&nbsp;</div>
    <div id="{{ i.ID }}bib" style="display:none;">
      <div id="bibtex">
	  <table><tr><td>
      <pre style="white-space: pre-line; word-wrap: break-word;">
	    {% if i.ENTRYTYPE=="inproceedings" %}@inproceedings{% raw %}{{% endraw %}{{i.ID}},
            &nbsp;&nbsp;author={% raw %}{{% endraw %}{{ i.author | replace: ",", " and" }}},
            &nbsp;&nbsp;title={% raw %}{{% endraw %}{{ i.title }}},
            &nbsp;&nbsp;year={% raw %}{{% endraw %}{{ i.year }}},
            &nbsp;&nbsp;month={% raw %}{{% endraw %}{{ i.month }}},
	        &nbsp;&nbsp;booktitle={% raw %}{{% endraw %}{{i.booktitle}}},{%if i.pages%}
            &nbsp;&nbsp;pages={% raw %}{{% endraw %}{{i.page}}},{%endif%}
			&nbsp;&nbsp;doi={% raw %}{{% endraw %}https://doi.org/{{i.doi}}},
	      }
        {% elsif i.ENTRYTYPE=="article" %}@article{% raw %}{{% endraw %}{{i.ID}},
            &nbsp;&nbsp;author={% raw %}{{% endraw %}{{ i.author | replace: ",", " and" }}},
            &nbsp;&nbsp;title={% raw %}{{% endraw %}{{ i.title }}},
            &nbsp;&nbsp;journal={% raw %}{{% endraw %}{{i.journal}}}, 
            &nbsp;&nbsp;year={% raw %}{{% endraw %}{{ i.year }}},{%if i.month %} 
			&nbsp;&nbsp;month={% raw %}{{% endraw %}{{ i.month }}}, {%endif%}{%if i.volume%}
	        &nbsp;&nbsp;volume={% raw %}{{% endraw %}{{i.volume}}},{%endif%}{%if i.issue%}
	        &nbsp;&nbsp;number={% raw %}{{% endraw %}{{i.issue}}},{%endif%}{%if i.pages%}
            &nbsp;&nbsp;pages={% raw %}{{% endraw %}{{i.pages}}},{%endif%}
			&nbsp;&nbsp;doi={% raw %}{{% endraw %}https://doi.org/{{i.doi}}},
	      }
	    {% elsif i.ENTRYTYPE=="book" %}@book{% raw %}{{% endraw %}{{i.ID}},
            &nbsp;&nbsp;author={% raw %}{{% endraw %}{{ i.author | replace: ",", " and" }}},
            &nbsp;&nbsp;title={% raw %}{{% endraw %}{{ i.title }}},
	        &nbsp;&nbsp;publisher={% raw %}{{% endraw %}{{i.publisher}}}, 
            &nbsp;&nbsp;year={% raw %}{{% endraw %}{{ i.year }}},
	      }
	    {% elsif i.ENTRYTYPE=="misc" %}@misc{% raw %}{{% endraw %}{{i.ID}},
            &nbsp;&nbsp;author={% raw %}{{% endraw %}{{ i.author | replace: ",", " and" }}},
            &nbsp;&nbsp;title={% raw %}{{% endraw %}{{ i.title }}},
	        &nbsp;&nbsp;eprint={% raw %}{{% endraw %}{{i.eprint}}}, 
			&nbsp;&nbsp;archivePrefix={arXiv},
			&nbsp;&nbsp;url={https://arxiv.org/abs/{{i.eprint}}},
            &nbsp;&nbsp;year={% raw %}{{% endraw %}{{ i.year }}},
            &nbsp;&nbsp;year={% raw %}{{% endraw %}{{ i.month }}},
	      }        
		{% endif %}</pre>
	  </td></tr></table>
	  </div>
	  <!--<button onclick="copyBibToClipboard()">Copy Bibtex</button>-->
    </div>
  </div>
{% endfor %}

<html>
  <body>
    <script>
      const urlParams = new URLSearchParams(window.location.search);
      const myVar = urlParams.get('param'); 
      document.getElementById(myVar).style.display = 'block';
      document.getElementById(myVar+"bib").style.display = 'block';
	</script>
	<script>
        function copyAbstractToClipboard() {
          const textToCopy = document.getElementById("abstract").innerText;
          navigator.clipboard.writeText(textToCopy)
          .then(() => { alert("Text copied to clipboard!"); })
          .catch(err => { alert("Failed to copy text: " + err); });
        }
    </script>
	<script>
        function copyBibToClipboard() {
          const textToCopy = document.getElementById("bibtex").innerText;
          navigator.clipboard.writeText(textToCopy)
          .then(() => { alert("Text copied to clipboard!"); })
          .catch(err => { alert("Failed to copy text: " + err); });
        }
    </script>
  </body>
</html>
