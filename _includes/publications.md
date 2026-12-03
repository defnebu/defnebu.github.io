## Publications {#publications}

<ol class="publications-list">
{% for publication in site.data.publications.main %}
  <li>
    <span class="publication-title">
      {% if publication.pdf %}<a href="{{ publication.pdf }}">{{ publication.title }}</a>
      {% elsif publication.page %}<a href="{{ publication.page }}">{{ publication.title }}</a>
      {% else %}{{ publication.title }}{% endif %}
    </span><br>
    {{ publication.authors }}<br>
    <span class="publication-meta"><em>{{ publication.journal | default: publication.conference }}</em>{% if publication.year %}, {{ publication.year }}{% endif %}</span>
    {% if publication.pdf or publication.code or publication.page or publication.bibtex %}
    <br><span class="publication-links">
      {% if publication.pdf %}<a href="{{ publication.pdf }}">PDF</a>{% endif %}
      {% if publication.code %}<a href="{{ publication.code }}">Code</a>{% endif %}
      {% if publication.page %}<a href="{{ publication.page }}">Project page</a>{% endif %}
      {% if publication.bibtex %}<a href="{{ publication.bibtex }}">BibTeX</a>{% endif %}
    </span>
    {% endif %}
  </li>
{% endfor %}
</ol>
