## Muuttuneet mukautukset

### Sidosasu

Sidosasu ei näkynyt, jos 020q-kenttä oli 020-kentän ainoa osakenttä.

Suomeksi
```
<!-- Sidosasu -->
[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
    <span class="label">Sidosasu: </span>
    <ul class="resource_list">
    [% FOREACH f IN record.field('020') %]
      <li>[% f.subfield('q') %]</li>
    [% END %]
    </ul>
  </span>
[% END %]
```
Ruotsiksi
```
[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
    <span class="label">Bokbinding: </span>
    <ul class="resource_list">
    [% FOREACH f IN record.field('020') %]
      <li>[% f.subfield('q') %]</li>
    [% END %]
    </ul>
  </span>
[% END %]
```

Englanniksi
```
[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
    <span class="label">Binding form: </span>
    <ul class="resource_list">
    [% FOREACH f IN record.field('020') %]
      <li>[% f.subfield('q') %]</li>
    [% END %]
    </ul>
  </span>
[% END %]
```