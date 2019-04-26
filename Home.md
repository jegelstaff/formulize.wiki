[Formulize Documentation](http://jegelstaff.github.io/formulize/).

Notes for upgrade...

Strict Mode in MySQL/MariaDB needs to be off

if you have written custom code using checkForLinks, arguments have changed and been reduced to just first four, plus unified_display and unified_delete (two booleans at the end to control if only connections where those properties are turned on, are returned).

theme/style.css needs:

.appcatspacer {
    width: 25%;
}