# DEPRECATED!!!
```diff
! Warning this page is considered deprecated as PrimeFaces now includes client and server locale bundles for various languages. 
! If you have an update or a new language please submit an issue https://github.com/primefaces/primefaces/issues
! Include your changes in the ticket.  
! American English below should be the template which you use for translating both server and client side messages.
```


## Info
Components like calendar, schedule and features such as client side validation use PrimeFaces Locales Javascript API to display localized values. Add the locales you support in a javascript file and reference it in your page. 

PrimeFaces only provides English translations by default, if you'd like to share translations, please contribute to this wiki.

## Server Localization
Server localization is handled by include a custom Messages.properties file for your language(s) in the location such as `\org\primefaces\Messages.properties` of your JAR or WAR file. For example for a German translation of this file you would include a default `Messages_de.properties` file.

### American English (Messages_en.properties)
```properties 
primefaces.calendar.DATE_INVALID_RANGE_MESSAGE_ID = {0}: Validation Error: Start date is greater than the end date.
primefaces.calendar.INVALID = {0}: Validation Error: Value is not valid.
primefaces.calendar.MAX_DATE = {0}: Validation Error: Value must be {2} or before.
primefaces.calendar.MIN_DATE = {0}: Validation Error: Value must be {1} or later.
primefaces.calendar.OUT_OF_RANGE = {0}: Validation Error: Value must be between {1} and {2}.
primefaces.captcha.INVALID = {0}: Validation Error: Value is not valid.
primefaces.captcha.INVALID_detail = {0}: ''{1}'' does not match the displayed text.
primefaces.data.EMPTY_MESSAGE = No records found.
primefaces.datatable.aria.FILTER_BY = Filter by {0}
primefaces.datatable.aria.HEADER_CHECKBOX_ALL = Select All
primefaces.datatable.SORT_ASC = Ascending
primefaces.datatable.SORT_DESC = Descending
primefaces.datatable.SORT_LABEL = Sort
primefaces.dialog.aria.CLOSE = Close
primefaces.fileupload.CLAM_AV_FILE = ClamAV has identified file '{0}' as potentially dangerous with message '{1}'
primefaces.fileupload.VIRUS_TOTAL_FILE = Virus Total has identified file '{0}' potentially dangerous
primefaces.input.aria.filter = Filter
primefaces.messages.aria.CLOSE = Close
primefaces.messages.aria.ERROR = Error
primefaces.messages.aria.FATAL = Fatal
primefaces.messages.aria.INFO = Information
primefaces.messages.aria.WARN = Warning
primefaces.paginator.aria.FIRST_PAGE = First Page
primefaces.paginator.aria.HEADER = Pagination
primefaces.paginator.aria.LAST_PAGE = Last Page
primefaces.paginator.aria.NEXT_PAGE = Next Page
primefaces.paginator.aria.PREVIOUS_PAGE = Previous Page
primefaces.paginator.aria.ROWS_PER_PAGE = Rows Per Page
primefaces.panel.aria.OPTIONS_MENU = Toggle Options Menu
primefaces.panel.aria.TOGGLE = Toggle Panel
primefaces.password.INVALID_MATCH = {0}: Validation Error.
primefaces.password.INVALID_MATCH_detail = {0} should match with {1}.
primefaces.rowgrouptoggler.aria.ROW_GROUP_TOGGLER = Toggle Row Group
primefaces.rowtoggler.aria.ROW_TOGGLER = Toggle Row
primefaces.slider.OUT_OF_RANGE = {0}: Validation Error: Value is out of range.
primefaces.tree.REQUIRED = {0}: Validation Error.
primefaces.tree.REQUIRED_detail = Selection is required.
```
### German (Messages_de.properties)

```properties
primefaces.calendar.DATE_INVALID_RANGE_MESSAGE_ID = {0}: Validierungsfehler: Startdatum ist größer als das Enddatum.
primefaces.calendar.INVALID = {0}: Überprüfungsfehler: Wert ist nicht gültig.
primefaces.calendar.MAX_DATE = {0}: Überprüfungsfehler: Wert muss {2} oder früher sein.
primefaces.calendar.MIN_DATE = {0}: Überprüfungsfehler: Wert muss {1} oder später sein.
primefaces.calendar.OUT_OF_RANGE = {0}: Überprüfungsfehler: Der Wert muss zwischen {1} und {2} liegen.
primefaces.captcha.INVALID = {0}: Überprüfungsfehler: Wert ist nicht gültig.
primefaces.captcha.INVALID_detail = {0}: ''{1}'' stimmt nicht mit dem angezeigten Text überein.
primefaces.data.EMPTY_MESSAGE = Keine Datensätze gefunden.
primefaces.datatable.aria.FILTER_BY = Filtern nach {0}
primefaces.datatable.aria.HEADER_CHECKBOX_ALL = Alles auswählen
primefaces.datatable.SORT_ASC = Aufsteigend
primefaces.datatable.SORT_DESC = Absteigend
primefaces.datatable.SORT_LABEL = Sortieren
primefaces.dialog.aria.CLOSE = Schließen
primefaces.fileupload.CLAM_AV_FILE = ClamAV hat die Datei '{0}' mit der Meldung '{1}' als potentiell gefährlich identifiziert
primefaces.fileupload.VIRUS_TOTAL_FILE = Virus Total hat die Datei '{0}' als potentiell gefährlich identifiziert
primefaces.input.aria.filter = Filter
primefaces.messages.aria.CLOSE = Schließen
primefaces.messages.aria.ERROR = Fehler
primefaces.messages.aria.FATAL = Schwerwiegender Fehler
primefaces.messages.aria.INFO = Information
primefaces.messages.aria.WARN = Warnung
primefaces.paginator.aria.FIRST_PAGE = Erste Seite
primefaces.paginator.aria.HEADER = Seitenumbruch
primefaces.paginator.aria.LAST_PAGE = Letzte Seite
primefaces.paginator.aria.NEXT_PAGE = Nächste Seite
primefaces.paginator.aria.PREVIOUS_PAGE = Vorherige Seite
primefaces.paginator.aria.ROWS_PER_PAGE = Zeilen pro Seite
primefaces.panel.aria.OPTIONS_MENU = Optionsmenü umschalten
primefaces.panel.aria.TOGGLE = Bedienfeld ein- und ausblenden
primefaces.password.INVALID_MATCH = {0}: Validierungsfehler.
primefaces.password.INVALID_MATCH_detail = {0} sollte mit {1} übereinstimmen.
primefaces.rowgrouptoggler.aria.ROW_GROUP_TOGGLER = Zeilengruppe umschalten
primefaces.rowtoggler.aria.ROW_TOGGLER = Zeile umschalten
primefaces.slider.OUT_OF_RANGE = {0}: Validierungsfehler: Wert liegt außerhalb des Bereichs.
primefaces.tree.REQUIRED = {0}: Überprüfungsfehler.
primefaces.tree.REQUIRED_detail = Auswahl ist zwingend erforderlich.
```
### Italian (Messages_it.properties)
```properties 
primefaces.captcha.INVALID = {0}: Errore di validazione: Valore non valido.
primefaces.captcha.INVALID_detail = {0}: ''{1}'' non corrisponde al testo visualizzato.
primefaces.password.INVALID_MATCH = {0}: Errore di validazione.
primefaces.password.INVALID_MATCH_detail = {0} dovrebbe corrispondere a {1}.
primefaces.tree.REQUIRED = {0}: Errore di validazione.
primefaces.tree.REQUIRED_detail = È richiesta una selezione.
primefaces.datatable.aria.FILTER_BY = Filtra per {0}
primefaces.paginator.aria.HEADER = Paginazione
primefaces.paginator.aria.FIRST_PAGE = Prima pagina
primefaces.paginator.aria.PREVIOUS_PAGE = Pagina precedente
primefaces.paginator.aria.NEXT_PAGE = Pagina successiva
primefaces.paginator.aria.LAST_PAGE = Ultima pagina
primefaces.paginator.aria.ROWS_PER_PAGE = Righe per pagina
primefaces.datatable.aria.HEADER_CHECKBOX_ALL = Seleziona tutto
primefaces.dialog.aria.CLOSE = Chiudi
primefaces.messages.aria.CLOSE = Chiudi
primefaces.messages.aria.INFO = Informazione
primefaces.messages.aria.ERROR = Errore
primefaces.messages.aria.WARN = Attenzione
primefaces.messages.aria.FATAL = Fatale
primefaces.rowtoggler.aria.ROW_TOGGLER = Seleziona/deseleziona riga
primefaces.datatable.SORT_LABEL = Ordina
primefaces.datatable.SORT_ASC = Crescente
primefaces.datatable.SORT_DESC = Decrescente
primefaces.rowgrouptoggler.aria.ROW_GROUP_TOGGLER = Seleziona/deseleziona gruppo di righe
primefaces.slider.OUT_OF_RANGE = {0}: Errore di validazione: Il valore è fuori intervallo.
primefaces.calendar.OUT_OF_RANGE = {0}: Errore di validazione: Il valore dev''essere compreso tra {1} e {2}.
primefaces.calendar.MIN_DATE = {0}: Errore di validazione: Il valore dev''essere {1} o successivo.
primefaces.calendar.MAX_DATE = {0}: Errore di validazione: Il valore dev''essere {2} o precedente.
primefaces.calendar.INVALID = {0}: Errore di validazione: Valore non valido.
primefaces.calendar.DATE_INVALID_RANGE_MESSAGE_ID = {0}: Errore di validazione: La data d''inizio è successiva alla data di fine.
primefaces.panel.aria.TOGGLE = Pannello di selezione
primefaces.panel.aria.OPTIONS_MENU = Menu di selezione opzioni
primefaces.fileupload.VIRUS_TOTAL_FILE = Virus Total ha identificato il file '{0}' come potenzialmente dannoso
primefaces.fileupload.CLAM_AV_FILE = ClamAV ha identificato il file '{0}' come potenzialmente dannoso con messaggio '{1}'
primefaces.input.aria.filter = Filtro
```
### Brazilian Portuguese (Messages_pt_BR.properties)
```properties
primefaces.calendar.DATE_INVALID_RANGE_MESSAGE_ID = {0}: Erro de validação: Data de início é maior que a data de término.
primefaces.calendar.INVALID = {0}: Erro de validação: Valor não é válido.
primefaces.calendar.MAX_DATE = {0}: Erro de validação: Valor deve ser {2} ou anterior.
primefaces.calendar.MIN_DATE = {0}: Erro de validação: Valor deve ser {1} ou posterior.
primefaces.calendar.OUT_OF_RANGE = {0}: Erro de validação: Valor deve estar entre {1} e {2}.
primefaces.captcha.INVALID = {0}: Erro de validação: Valor não é válido.
primefaces.captcha.INVALID_detail = {0}: ''{1}'' não corresponde ao texto exibido.
primefaces.data.EMPTY_MESSAGE = Nenhum registro encontrado.
primefaces.datatable.SORT_ASC = Crescente
primefaces.datatable.SORT_DESC = Decrescente
primefaces.datatable.SORT_LABEL = Ordenar
primefaces.datatable.aria.FILTER_BY = Filtrar por {0}
primefaces.datatable.aria.HEADER_CHECKBOX_ALL = Selecionar tudo
primefaces.dialog.aria.CLOSE = Fechar
primefaces.fileupload.CLAM_AV_FILE = ClamAV identificou o arquivo '{0}' como potencialmente perigoso com a mensagem: '{1}'
primefaces.fileupload.VIRUS_TOTAL_FILE = Virus Total identificou o arquivo '{0}' como potencialmente perigoso
primefaces.input.aria.filter = Filtro
primefaces.messages.aria.CLOSE = Fechar
primefaces.messages.aria.ERROR = Erro
primefaces.messages.aria.FATAL = Fatal
primefaces.messages.aria.INFO = Informação
primefaces.messages.aria.WARN = Alerta
primefaces.paginator.aria.FIRST_PAGE = Primeira página
primefaces.paginator.aria.HEADER = Paginação
primefaces.paginator.aria.LAST_PAGE = Última página
primefaces.paginator.aria.NEXT_PAGE = Próxima página
primefaces.paginator.aria.PREVIOUS_PAGE = Página anterior
primefaces.paginator.aria.ROWS_PER_PAGE = Linhas por página
primefaces.panel.aria.OPTIONS_MENU = Alternar menu de opções
primefaces.panel.aria.TOGGLE = Alternar painel
primefaces.password.INVALID_MATCH = {0}: Erro de validação.
primefaces.password.INVALID_MATCH_detail = {0} deve combinar com {1}.
primefaces.rowgrouptoggler.aria.ROW_GROUP_TOGGLER = Alternar grupo
primefaces.rowtoggler.aria.ROW_TOGGLER = Alternar linha
primefaces.slider.OUT_OF_RANGE = {0}: Erro de validação: Valor está fora do intervalo.
primefaces.tree.REQUIRED = {0}: Erro de validação.
primefaces.tree.REQUIRED_detail = Seleção é obrigatória.
```

### Spanish (Messages_es.properties)
```properties
primefaces.calendar.DATE_INVALID_RANGE_MESSAGE_ID = {0}: Error de validación: La fecha de inicio es mayor que la fecha de finalización.
primefaces.calendar.INVALID = {0}: Error de validación: El valor no es válido.
primefaces.calendar.MAX_DATE = {0}: Error de validación: El valor debe ser {2} o anterior.
primefaces.calendar.MIN_DATE = {0}: Error de validación: El valor debe ser {1} o posterior.
primefaces.calendar.OUT_OF_RANGE = {0}: Error de validación: El valor debe estar entre {1} y {2}.
primefaces.captcha.INVALID = {0}: Error de validación: El valor no es válido.
primefaces.captcha.INVALID_detail = {0}: ''{1}'' no coincide con el texto mostrado.
primefaces.data.EMPTY_MESSAGE = No se encontraron registros.
primefaces.datatable.aria.FILTER_BY=Filtrar por {0}
primefaces.datatable.aria.HEADER_CHECKBOX_ALL=Seleccionar todo
primefaces.datatable.SORT_ASC=Ascendente
primefaces.datatable.SORT_DESC=Descendente
primefaces.datatable.SORT_LABEL=Ordenar
primefaces.dialog.aria.CLOSE=Cerrar
primefaces.fileupload.CLAM_AV_FILE = ClamAV ha identificado el archivo '{0}' como potencialmente peligroso con el mensaje '{1}'
primefaces.fileupload.VIRUS_TOTAL_FILE = Virus Total ha identificado el archivo '{0}' como potencialmente peligroso
primefaces.input.aria.filter = Filtrar
primefaces.messages.aria.CLOSE = Cerrar
primefaces.messages.aria.ERROR = Error
primefaces.messages.aria.FATAL = Fatal
primefaces.messages.aria.INFO = Información
primefaces.messages.aria.WARN = Advertencia
primefaces.paginator.aria.FIRST_PAGE=Primera página
primefaces.paginator.aria.HEADER=Paginación
primefaces.paginator.aria.LAST_PAGE=Última página
primefaces.paginator.aria.NEXT_PAGE=Página siguiente
primefaces.paginator.aria.PREVIOUS_PAGE=Página anterior
primefaces.paginator.aria.ROWS_PER_PAGE=Filas por página
primefaces.panel.aria.OPTIONS_MENU = Menú de opciones alterar panel
primefaces.panel.aria.TOGGLE = Alternar panel
primefaces.password.INVALID_MATCH = {0}: Error de validación.
primefaces.password.INVALID_MATCH_detail = {0} debería coincidir con {1}.
primefaces.rowgrouptoggler.aria.ROW_GROUP_TOGGLER = Alternar grupo de filas
primefaces.rowtoggler.aria.ROW_TOGGLER=Alternar fila
primefaces.slider.OUT_OF_RANGE = {0}: Error de validación: el valor está fuera de rango.
primefaces.tree.REQUIRED = {0}: Error de validación.
primefaces.tree.REQUIRED_detail = Se requiere selección.
```

## Client Localization
This is handled with a client side api called PrimeFaces Locales. A client side locale is basically a javascript object with various settings, en_US is the default locale provided out of the box. In case you need to support another locale, settings should be extended with the new information.

### American English
```js
PrimeFaces.locales ['en_US'] = {
    closeText: 'Close',
    prevText: 'Previous',
    nextText: 'Next',
    monthNames: ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'],
    monthNamesShort: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    dayNames: ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
    dayNamesShort: ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'],
    dayNamesMin: ['S', 'M', 'T', 'W ', 'T', 'F ', 'S'],
    weekHeader: 'Week',
    weekNumberTitle: 'W',
    firstDay: 0,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Only Time',
    timeText: 'Time',
    hourText: 'Hour',
    minuteText: 'Minute',
    secondText: 'Second',
    currentText: 'Current Date',
    ampm: false,
    year: 'Year',
    month: 'Month',
    week: 'Week',
    day: 'Day',
    list: 'Agenda',
    allDayText: 'All Day',
    moreLinkText: 'More...',
    noEventsText: 'No Events',
    today: 'Today',
    clear: 'Clear',
    aria: {
        'paginator.PAGE': 'Page {0}',
        'calendar.BUTTON': 'Show Calendar',
        'datatable.sort.ASC': 'activate to sort column ascending',
        'datatable.sort.DESC': 'activate to sort column descending',
        'columntoggler.CLOSE': 'Close',
        'overlaypanel.CLOSE': 'Close'
    },
    messages: {  //optional for Client Side Validation
        'javax.faces.component.UIInput.REQUIRED': '{0}: Validation Error: Value is required.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' must be a number consisting of one or more digits.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' must be a number between -2147483648 and 2147483647. Example: {1}.',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' must be a number consisting of one or more digits.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' must be a number between 4.9E-324 and 1.7976931348623157E308. Example: {1}.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' must be a signed decimal number.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' must be a signed decimal number consisting of zero or more digits, that may be followed by a decimal point and fraction. Example: {1}.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' must be a number consisting of one or more digits.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' must be a number consisting of one or more digits. Example: {1}.',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' must be a number between 0 and 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' must be a number between 0 and 255. Example: {1}.',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' must be a valid character.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' must be a valid ASCII character.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' must be a number consisting of one or more digits.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' must be a number between -32768 and 32767. Example: {1}.',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' must be \'true\' or \'false\'.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' must be \'true\' or \'false\'.  Any value other than \'true\' will evaluate to \'false\'.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Validation Error: Value is greater than allowable maximum of \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Validation Error: Value is less than allowable minimum of \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Validation Error: Specified attribute is not between the expected values of {0} and {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Validation Error: Value is not of the correct type.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Validation Error: Value is greater than allowable maximum of \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Validation Error: Value is less than allowable minimum of \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Validation Error: Specified attribute is not between the expected values of {0} and {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Validation Error: Value is not of the correct type.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' must be a number consisting of one or more digits.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' must be a number between 1.4E-45 and 3.4028235E38  Example: {1}.',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' could not be understood as a date.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\' could not be understood as a date. Example: {1}.',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' could not be understood as a time.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' could not be understood as a time. Example: {1}.',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' could not be understood as a date and time.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' could not be understood as a date and time. Example: {1}.',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: A \'pattern\' or \'type\' attribute must be specified to convert the value \'{0}\'.',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' could not be understood as a currency value.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' could not be understood as a currency value. Example: {1}.',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' could not be understood as a percentage.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' could not be understood as a percentage. Example: {1}.',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' could not be understood as a number.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' could not be understood as a number. Example: {1}.',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' could not be understood as a number pattern.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' could not be understood as a number pattern. Example: {1}.',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Validation Error: Length is less than allowable minimum of \'{0}\'.',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Validation Error: Length is greater than allowable maximum of \'{0}\'.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Regex pattern must be set.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Regex pattern must be set to non-empty value.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Regex Pattern not matched.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Regex pattern of \'{0}\' not matched.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Error in regular expression.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Error in regular expression, \'{0}\'.',
        //optional for bean validation integration in client side validation
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'must be false.',
        'javax.validation.constraints.AssertTrue.message': 'must be true.',
        'javax.validation.constraints.DecimalMax.message': 'must be less than or equal to {0}.',
        'javax.validation.constraints.DecimalMin.message': 'must be greater than or equal to {0}.',
        'javax.validation.constraints.Digits.message': 'numeric value out of bounds (&lt;{0} digits&gt;.&lt;{1} digits&gt; expected).',
        'javax.validation.constraints.Future.message': 'must be in the future.',
        'javax.validation.constraints.Max.message': 'must be less than or equal to {0}.',
        'javax.validation.constraints.Min.message': 'must be greater than or equal to {0}.',
        'javax.validation.constraints.NotNull.message': 'may not be null.',
        'javax.validation.constraints.Null.message': 'must be null.',
        'javax.validation.constraints.Past.message': 'must be in the past.',
        'javax.validation.constraints.Pattern.message': 'must match "{0}".',
        'javax.validation.constraints.Size.message': 'size must be between {0} and {1}.'
    }
};
```

### Arabic

```js
PrimeFaces.locales ['ar'] = {
    closeText: 'إغلاق',
    prevText: 'السابق',
    nextText: 'التالي',
    currentText: 'الحالي',
    monthNames: ['يناير','فبراير','مارس', 'ابريل','مايو','يونيو','يوليو','أغسطس','سبتمبر','أكتوبر','نوفمبر','ديسمبر'],
    monthNamesShort: ['يناير','فبراير','مارس', 'ابريل','مايو','يونيو','يوليو','أغسطس','سبتمبر','أكتوبر','نوفمبر','ديسمبر'],
    dayNames: ['يوم الأحد‎', 'يوم الإثنين‎', 'يوم الثلاثاء‎', '‏يوم الأَرْبعاء‎', '‏يوم الخَمِيس‎', 'يوم الجُمْعَة‎‎', 'يوم السَّبْت'],
    dayNamesShort: ['الأحد‎', 'الإثنين‎', 'الثلاثاء‎', 'الأَرْبعاء‎', 'الخَمِيس‎', 'الجُمْعَة‎‎', 'السَّبْت'],
    dayNamesMin: ['الأحد‎', 'الإثنين‎', 'الثلاثاء‎', 'الأَرْبعاء‎', 'الخَمِيس‎', 'الجُمْعَة‎‎', 'السَّبْت'],
    weekHeader: 'الأسبوع',
    firstDay: 1,
    isRTL: true,
    showMonthAfterYear: false,
    yearSuffix:'' ,
    timeOnlyTitle: 'الوقت فقط' ,
    timeText: 'الوقت' ,
    hourText: 'ساعة',
    minuteText: 'دقيقة',
    secondText: 'ثانية',
    ampm: false,
    month: 'الشهر',
    week: 'الأسبوع',
    day: 'اليوم',
    allDayText: 'سا ئراليوم'
};

```

### Brazilian Portuguese

```js
PrimeFaces.locales ['pt_BR'] = {
    closeText: 'Fechar',
    prevText: 'Anterior',
    nextText: 'Próximo',
    monthNames: ['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'],
    monthNamesShort: ['Jan','Fev','Mar','Abr','Mai','Jun', 'Jul','Ago','Set','Out','Nov','Dez'],
    dayNames: ['Domingo','Segunda','Terça','Quarta','Quinta','Sexta','Sábado'],
    dayNamesShort: ['Dom','Seg','Ter','Qua','Qui','Sex','Sáb'],
    dayNamesMin: ['D','S','T','Q','Q','S','S'],
    weekHeader: 'Semana',
    weekNumberTitle: 'Sm',
    firstDay: 0,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix:'',
    timeOnlyTitle: 'Somente Horas',
    timeText: 'Tempo',
    hourText: 'Hora',
    minuteText: 'Minuto',
    secondText: 'Segundo',
    currentText: 'Data Atual',
    ampm: false,
    year: 'Ano',
    month: 'Mês',
    week: 'Semana',
    day: 'Dia',
    list: 'Agenda',
    allDayText: 'Todo o dia',
    moreLinkText: 'Mais...',
    noEventsText: 'Sem Eventos',
    today: 'Hoje',
    clear: 'Limpar',
    aria: {
        'paginator.PAGE': 'Página {0}',
        'calendar.BUTTON': 'Mostrar Calendário',
        'datatable.sort.ASC': 'ative para classificar a coluna em ordem crescente',
        'datatable.sort.DESC': 'ative para classificar a coluna em ordem decrescente',
        'columntoggler.CLOSE': 'Fechar',
        'overlaypanel.CLOSE': 'Fechar'
    },
    messages: {  //optional for Client Side Validation
        'javax.faces.component.UIInput.REQUIRED': '{0}: Erro de validação: é necessário um valor.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' deve ser um número contendo um ou mais dígitos.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' deve ser um número entre -2147483648 e 2147483647 Exemplo: {1}.',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' deve ser um número contendo um ou mais dígitos.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' deve ser um número entre 4.9E-324 e 1.7976931348623157E308 Exemplo: {1}.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' deve ser um número decimal assinalado.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' deve ser um número decimal assinalado contendo zero ou mais dígitos, que podem ser seguidos por um ponto decimal e uma fração. Exemplo {1}.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' deve ser um número contendo um ou mais dígitos.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' deve ser um número contendo um ou mais dígitos. Exemplo {1}.',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' deve ser um número entre 0 e 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' deve ser um número entre 0 e 255. Exemplo: {1}.',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' deve ser um caractere válido.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' deve ser um caractere ASCII válido.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' deve ser um número contendo um ou mais dígitos.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' deve ser um número entre -32768 e 32767 Exemplo: {1}.',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' deve ser \'verdadeiro\' ou \'falso\'.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' deve ser \'verdadeiro\' ou \'falso\'. Qualquer valor diferente de \'verdadeiro\' será alterado para \'falso\'.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Erro de validação: o valor é maior que o máximo permitido de \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Erro de validação: O valor é menor que o mínimo permitido de \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Erro de validação: O atributo especificado não está entre os valores esperados de {0} e {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Erro de validação: O valor não é do tipo correto.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Erro de validação: o valor é maior que o máximo permitido de \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Erro de validação: o valor é menor que o mínimo permitido de \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Erro de validação: o atributo especificado não está entre os valores esperados de {0} e {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Erro de validação: O valor não é do tipo correto.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' deve ser um número contendo um ou mais dígitos.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' deve ser um número entre 1.4E-45 e 3.4028235E38 Exemplo: {1}.',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' não pode ser convertido para uma data.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\' não pode ser convertido para uma data. Exemplo {1}.',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' não pode ser convertido para uma hora.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' não pode ser convertido para uma hora. Exemplo {1}.',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' não pode ser convertido para data e hora.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' não pode ser convertido para uma data e hora. Exemplo {1}',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Um atributo \'padrão\' ou \'tipo\' deve ser especificado para converter o valor \'{0}\'.',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' não pode ser convertido para um valor de moeda.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' não pode ser convertido para um valor de moeda. Exemplo {1}.',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' não pode ser convertido para uma porcentagem.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' não pode ser convertido para uma porcentagem. Exemplo {1}.',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' não pode ser convertido para um número.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' não é um número. Exemplo {1}.',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' não é uma expressão regular de número.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' não é uma expressão regular de número. Exemplo {1}.',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Erro de validação: o tamanho é menor que o mínimo permitido de \'{0}\'.',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Erro de validação: o tamanho é maior que o máximo permitido de \'{0}\'.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'A expressão regular deve ser configurado.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'A expressão regular deve ser definido como valor não vazio.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Expressão regular não combina.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Expressão regular \'{0}\' não combina.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Erro na expressão regular.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Erro na expressão regular, \'{0}\'.',
        //optional for bean validation integration in client side validation
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'deve ser falso.',
        'javax.validation.constraints.AssertTrue.message': 'deve ser verdadeiro.',
        'javax.validation.constraints.DecimalMax.message': 'deve ser menor ou igual a {0}.',
        'javax.validation.constraints.DecimalMin.message': 'deve ser maior ou igual a {0}.',
        'javax.validation.constraints.Digits.message': 'valor numérico fora dos limites (&lt;{0} digitos&gt;.&lt;{1} digitos&gt; esperado).',
        'javax.validation.constraints.Future.message': 'deve estar no futuro.',
        'javax.validation.constraints.Max.message': 'deve ser menor ou igual a {0}',
        'javax.validation.constraints.Min.message': 'deve ser maior ou igual a {0}.',
        'javax.validation.constraints.NotNull.message': 'não pode ser nulo.',
        'javax.validation.constraints.Null.message': 'deve ser nulo.',
        'javax.validation.constraints.Past.message': 'deve estar no passado.',
        'javax.validation.constraints.Pattern.message': 'deve corresponder "{0}".',
        'javax.validation.constraints.Size.message': 'o tamanho deve estar entre {0} e {1}.'
    }
};
```

### Catalan

```js
PrimeFaces.locales['ca'] = {
    closeText: 'Tancar',
    prevText: 'Anterior',
    nextText: 'Següent',
    monthNames: ['Gener','Febrer', 'Març', 'Abril', 'Maig', 'Juny', 'Juliol', 'Agost', 'Setembre', 'Octubre', 'Novembre', 'Desembre'],
    monthNamesShort: ['Gen', 'Feb', 'Mar', 'Abr', 'Mai', 'Jun','Jul','Ago','Set','Oct','Nov','Des'],
    dayNames: ['Diumenge','Dilluns','Dimarts','Dimecres','Dijous','Divendres','Dissabte'],
    dayNamesShort: ['Dmg','Dl', 'Dmt', 'Dmc', 'Dj', 'Dv', 'Ds'],
    dayNamesMin: ['Dg','Dl','Dt','Dc','Dj','Dv','Ds'],
    weekHeader: 'Setmana',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Només hora',
    timeText: 'Temps',
    hourText: 'Hora',
    minuteText: 'Minut',
    secondText: 'Segon',
    currentText: 'Data actual',
    ampm: false,
    month: 'Mes',
    week: 'Setmana',
    day: 'Dia',
    allDayText : 'Tot el dia'
};
```

### Croatian

```js
PrimeFaces.locales['hr'] = {
		closeText : 'Zatvori',
		prevText : 'Prethodni',
		nextText : 'Slijedeći',
		monthNames : [ 'Siječanj', 'Veljača', 'Ožujak', 'Travanj', 'Svibanj', 'Lipanj', 'Srpanj', 'Kolovoz', 'Rujan', 'Listopad', 'Studeni', 'Prosinac' ],
		monthNamesShort : [ 'Sij', 'Velj', 'Ožu', 'Tra', 'Svi', 'Lip', 'Srp', 'Kol', 'Ruj', 'Lis', 'Stu', 'Pro' ],
		dayNames : [ 'Nedjelja', 'Ponedjeljak', 'Utorak', 'Srijeda', 'Četvrtak', 'Petak', 'Subota' ],
		dayNamesShort : [ 'Ne', 'Po', 'Ut', 'Sr', 'Če', 'Pe', 'Su' ],
		dayNamesMin : [ 'N', 'P', 'U', 'S ', 'Č', 'P ', 'S' ],
		weekHeader : 'Tjedan',
		firstDay : 1,
		isRTL : false,
		showMonthAfterYear : false,
		yearSuffix : '',
		timeOnlyTitle : 'Samo vrijeme',
		timeText : 'Vrijeme',
		hourText : 'Sat',
		minuteText : 'Minuta',
		secondText : 'Sekunda',
		currentText : 'Sada',
		ampm : false,
		month : 'Mjesec',
		week : 'Tjedan',
		day : 'Dan',
		allDayText : 'Cijeli dan'
};
```

### Czech

```js
PrimeFaces.locales ['cs_CZ'] = {
    closeText: 'Zavřít',
    prevText: 'Předchozí',
    nextText: 'Následující',
    monthNames: ['Leden', 'Únor', 'Březen', 'Duben', 'Květen', 'Červen', 'Červenec', 'Srpen', 'Září', 'Říjen', 'Listopad', 'Prosinec'],
    monthNamesShort: ['Led', 'Úno', 'Bře', 'Dub', 'Kvě', 'Čer', 'Čvc', 'Srp', 'Zář', 'Říj', 'Lis', 'Pro'],
    dayNames: ['Neděle', 'Pondělí', 'Úterý', 'Středa', 'Čtvrtek', 'Pátek', 'Sobota'],
    dayNamesShort: ['Ne', 'Po', 'Út', 'St', 'Čt', 'Pá', 'So'],
    dayNamesMin: ['Ne', 'Po', 'Út', 'St', 'Čt', 'Pá', 'So'],
    weekHeader: 'Týden',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Pouze čas',
    timeText: 'Čas',
    hourText: 'Hodina',
    minuteText: 'Minuta',
    secondText: 'Sekunda',
    currentText: 'Nyní',
    ampm: false,
    month: 'Měsíc',
    week: 'Týden',
    day: 'Den',
    allDayText: 'Celý den'
};
```

### Dutch

```js
/** Dutch */
PrimeFaces.locales['nl'] = {
    closeText: 'Sluit',
    prevText: 'Terug',
    nextText: 'Volgende',
    currentText: 'Huidig',
    monthNames: ['Januari', 'Februari', 'Maart', 'April', 'Mei', 'Juni', 'Juli', 'Augustus', 'September', 'Oktober', 'November', 'December'],
    monthNamesShort: ['jan', 'feb', 'mrt', 'apr', 'mei', 'jun', 'jul', 'aug', 'sep', 'okt', 'nov', 'dec'],
    dayNames: ['Zondag', 'Maandag', 'Dinsdag', 'Woensdag', 'Donderdag', 'Vrijdag', 'Zaterdag'],
    dayNamesShort: ['zo', 'ma', 'di', 'wo', 'do', 'vr', 'za'],
    dayNamesMin: ['Zo', 'Ma', 'Di', 'Wo ', 'Do', 'Vr ', 'Za'],
    weekHeader: 'Week',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Alleen tijd',
    timeText: 'Tijd',
    hourText: 'Uur',
    minuteText: 'Minuut',
    secondText: 'Seconde',
    ampm: false,
    month: 'Maand',
    week: 'Week',
    day: 'Dag',
    allDayText: 'Alle dagen',
    aria: {
        'paginator.PAGE': 'Pagina {0}',
        'calendar.BUTTON': 'Toon kalender',
        'datatable.sort.ASC': 'Activeer om kolom oplopend te sorteren',
        'datatable.sort.DESC': 'Activeer om kolom aflopend te sorteren',
        'columntoggler.CLOSE': 'Sluit',
        'overlaypanel.CLOSE': 'Sluit'
    },
    messages: { //optional for Client Side Validation
        'javax.faces.component.UIInput.REQUIRED': '{0}: Validatiefout: Waarde is vereist.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' moet een getal zijn van één of meer cijfers.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' moet een getal zijn tussen -2147483648 en 2147483647. Voorbeeld: {1}.',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' moet een getal zijn van één of meer cijfers.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' moet een getal zijn tussen 4.9E-324 en 1.7976931348623157E308. Voorbeeld: {1}.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' moet een decimaal getal met teken zijn.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' moet een decimaal getal met teken zijn dat bestaat uit nul of meer cijfers, eventueel gevolgd door cijfers achter een komma. Voorbeeld: {1}.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' moet een getal zijn van één of meer cijfers.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' moet een getal zijn van één of meer cijfers. Voorbeeld: {1}.',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' moet een getal zijn tussen 0 en 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' moet een getal zijn tussen 0 en 255. Voorbeeld: {1}.',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' moet een geldig teken zijn.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' moet een geldig ASCII-karakter zijn.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' moet een getal zijn van één of meer cijfers.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' moet een getal zijn tussen -32768 en 32767. Voorbeeld: {1}.',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' moet \'true\' (waar) of \'false\' (niet waar) zijn.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' moet \'true\' (waar) of \'false\' (niet waar) zijn. Waarden anders dan \'true\' (waar) worden geinterpreteerd als \'false\' (niet waar).',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Validatiefout: Waarde is hoger dan het toegestane maximum van \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Validatiefout: Waarde is lager dan het toegestane minimum van \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Validatiefout: Waarde valt niet binnen de toegestane reeks van {0} tot {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Validatiefout: Waarde is niet van het juiste type.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Validatiefout: Waarde is hoger dan het toegestane maximum van \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Validatiefout: Waarde is lager dan het toegestane minimum van \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Validatiefout: Waarde valt niet binnen de toegestane reeks van {0} tot {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Validatiefout: Waarde is niet van het juiste type.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' moet een getal zijn van één of meer cijfers.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' moet een getal zijn tussen 1.4E-45 en 3.4028235E38  Voorbeeld: {1}.',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' werd niet begrepen als een datum.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\' werd niet begrepen als een datum. Voorbeeld: {1}.',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' werd niet begrepen als een tijd.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' werd niet begrepen als een tijd. Voorbeeld: {1}.',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' werd niet begrepen als een datum en tijd.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' werd niet begrepen als een datum en tijd. Voorbeeld: {1}.',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Een \'pattern\' (patroon) of \'type\' attribuut zijn nodig om de waarde \'{0}\' te converteren.',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' werd niet begrepen als een valutawaarde.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' werd niet begrepen als een valutawaarde. Voorbeeld: {1}.',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' werd niet begrepen als een percentage.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' werd niet begrepen als een percentage. Voorbeeld: {1}.',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' werd niet begrepen als een getal.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' werd niet begrepen als een getal. Voorbeeld: {1}.',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' werd niet begrepen als een getalpatroon.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' werd niet begrepen als een getalpatroon. Voorbeeld: {1}.',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Validatiefout: Lengte is lager dan het toegestane minimum van \'{0}\'.',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Validatiefout: Lengte is hoger dan het toegestane minimum van \'{0}\'.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Patroon van de reguliere expressie moet zijn gezet.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Patroon van de reguliere expressie moet zijn gezet en mag niet leeg zijn.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Patroon van de reguliere expressie komt niet overeen.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Patroon van de reguliere expressie \'{0}\' komt niet overeen.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Fout in reguliere expressie.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Fout in reguliere expressie, \'{0}\'.',
        //optional for bean validation integration in client side validation
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'moet false (niet waar) zijn.',
        'javax.validation.constraints.AssertTrue.message': 'moet true (waar) zijn.',
        'javax.validation.constraints.DecimalMax.message': 'moet kleiner dan of gelijk aan zijn aan {0}.',
        'javax.validation.constraints.DecimalMin.message': 'moet groter dan of gelijk aan zijn aan {0}.',
        'javax.validation.constraints.Digits.message': 'getal valt buiten het domein (&lt;{0} waarde&gt;.&lt;{1} waarde&gt; verwacht).',
        'javax.validation.constraints.Future.message': 'moet in de toekomst zijn.',
        'javax.validation.constraints.Max.message': 'moet kleiner dan of gelijk aan zijn aan {0}.',
        'javax.validation.constraints.Min.message': 'moet groter dan of gelijk aan zijn aan {0}.',
        'javax.validation.constraints.NotNull.message': 'mag niet null (nihil) zijn.',
        'javax.validation.constraints.Null.message': 'moet null (nihil) zijn.',
        'javax.validation.constraints.Past.message': 'moet in het verleden zijn.',
        'javax.validation.constraints.Pattern.message': 'moet overeenkomen met "{0}".',
        'javax.validation.constraints.Size.message': 'grootte moet tussen {0} en {1} zijn.'
    }
 };
```

### French

```js
PrimeFaces.locales ['fr'] = {
   closeText: "Fermer",
   prevText: "Précédent",
   nextText: "Suivant",
   monthNames: ["Janvier", "Février", "Mars", "Avril", "Mai", "Juin", "Juillet", "Août", "Septembre", "Octobre", "Novembre", "Décembre" ],
   monthNamesShort: ["Jan", "Fév", "Mar", "Avr", "Mai", "Jun", "Jul", "Aoû", "Sep", "Oct", "Nov", "Déc" ],
   dayNames: ["Dimanche", "Lundi", "Mardi", "Mercredi", "Jeudi", "Vendredi", "Samedi"],
   dayNamesShort: ["Dim", "Lun", "Mar", "Mer", "Jeu", "Ven", "Sam"],
   dayNamesMin: ["D", "L", "M", "M", "J", "V", "S"],
   weekHeader: "Semaine",
   firstDay: 1,
   isRTL: false,
   showMonthAfterYear: false,
   yearSuffix:"",
   timeOnlyTitle: "Choisir l'heure",
   timeText: "Heure",
   hourText: "Heures",
   minuteText: "Minutes",
   secondText: "Secondes",
   currentText: "Maintenant",
   ampm: false,
   month: "Mois",
   week: "Semaine",
   day: "Jour",
   allDayText: "Toute la journée",
   messages: {
      // components
      "javax.faces.component.UIInput.CONVERSION" : "{0} : une erreur de conversion s'est produite."
      , "javax.faces.component.UIInput.REQUIRED" : "{0} : Erreur de validation : la valeur est requise."
      , "javax.faces.component.UIInput.UPDATE" : "{0} : Une erreur s'est produite lors du traitement des informations que vous avez entr\u00e9es."
      , "javax.faces.component.UISelectOne.INVALID" : "{0} : Erreur de validation : la valeur n'est pas valide."
      , "javax.faces.component.UISelectMany.INVALID" : "{0} : Erreur de validation : la valeur n'est pas valide."
      // converters
      , "javax.faces.converter.BigDecimalConverter.DECIMAL" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal sign\u00e9."
      , "javax.faces.converter.BigDecimalConverter.DECIMAL_detail" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal sign\u00e9 compos\u00e9 de z\u00e9ro ou plusieurs chiffres, lesquels peuvent \u00eatre suivis d'une d\u00e9cimale et d'une fraction.  Exemple : {1}"
      , "javax.faces.converter.BigIntegerConverter.BIGINTEGER" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compos\u00e9 d'un ou plusieurs chiffres."
      , "javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compos\u00e9 d'un ou plusieurs chiffres. Exemple : {1}"
      , "javax.faces.converter.BooleanConverter.BOOLEAN" : "{1} : '{0}' doit \u00eatre 'true' ou 'false'."
      , "javax.faces.converter.BooleanConverter.BOOLEAN_detail" : "{1} : '{0}' doit \u00eatre 'true' ou 'false'.  Toute valeur autre que 'true' sera \u00e9valu\u00e9e comme 'false'."
      , "javax.faces.converter.ByteConverter.BYTE" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compris entre 0 et 255."
      , "javax.faces.converter.ByteConverter.BYTE_detail" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compris entre 0 et 255.  Exemple : {1}"
      , "javax.faces.converter.CharacterConverter.CHARACTER" : "{1} : '{0}' doit \u00eatre un caract\u00e8re valide."
      , "javax.faces.converter.CharacterConverter.CHARACTER_detail" : "{1} : '{0}' doit \u00eatre un caract\u00e8re ASCII valide."
      , "javax.faces.converter.DateTimeConverter.DATE" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme une date."
      , "javax.faces.converter.DateTimeConverter.DATE_detail" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme une date. Exemple : {1}"
      , "javax.faces.converter.DateTimeConverter.TIME" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme une heure."
      , "javax.faces.converter.DateTimeConverter.TIME_detail" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme une heure. Exemple : {1}"
      , "javax.faces.converter.DateTimeConverter.DATETIME" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme une date et une heure."
      , "javax.faces.converter.DateTimeConverter.DATETIME_detail" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme une date et une heure. Exemple : {1}"
      , "javax.faces.converter.DateTimeConverter.PATTERN_TYPE" : "{1} : Un attribut 'pattern' ou 'type' doit \u00eatre sp\u00e9cifi\u00e9 pour la conversion de la valeur '{0}'."
      , "javax.faces.converter.DoubleConverter.DOUBLE" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compos\u00e9 d'un ou plusieurs chiffres."
      , "javax.faces.converter.DoubleConverter.DOUBLE_detail" : "{2} : '{0}' doit \u00eatre un nombre compris entre 4,9E-324 et 1,7976931348623157E308. Exemple : {1}"
      , "javax.faces.converter.EnumConverter.ENUM" : "{2} : '{0}' doit \u00eatre convertible en \u00e9num\u00e9ration."
      , "javax.faces.converter.EnumConverter.ENUM_detail" : "{2} : '{0}' doit \u00eatre convertible en \u00e9num\u00e9ration \u00e0 partir de l'\u00e9num\u00e9ration qui contient la constante '{1}'."
      , "javax.faces.converter.EnumConverter.ENUM_NO_CLASS" : "{1} : '{0}' doit \u00eatre convertible en \u00e9num\u00e9ration \u00e0 partir de l'\u00e9num\u00e9ration, mais aucune classe d'\u00e9num\u00e9ration n'a \u00e9t\u00e9 fournie."
      , "javax.faces.converter.EnumConverter.ENUM_NO_CLASS_detail" : "{1} : '{0}' doit \u00eatre convertible en \u00e9num\u00e9ration \u00e0 partir de l'\u00e9num\u00e9ration, mais aucune classe d'\u00e9num\u00e9ration n'a \u00e9t\u00e9 fournie."
      , "javax.faces.converter.FloatConverter.FLOAT" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compos\u00e9 d'un ou plusieurs chiffres."
      , "javax.faces.converter.FloatConverter.FLOAT_detail" : "{2} : '{0}' doit \u00eatre un nombre compris entre 1,4E-45 et 3,4028235E38. Exemple : {1}"
      , "javax.faces.converter.IntegerConverter.INTEGER" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compos\u00e9 d'un ou plusieurs chiffres."
      , "javax.faces.converter.IntegerConverter.INTEGER_detail" : "{2} : '{0}' doit \u00eatre un nombre compris entre -2147483648 et 2147483647. Exemple : {1}"
      , "javax.faces.converter.LongConverter.LONG" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compos\u00e9 d'un ou plusieurs chiffres."
      , "javax.faces.converter.LongConverter.LONG_detail" : "{2} : '{0}' doit \u00eatre un nombre compris entre -9223372036854775808 et 9223372036854775807. Exemple : {1}"
      , "javax.faces.converter.NumberConverter.CURRENCY" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme une devise."
      , "javax.faces.converter.NumberConverter.CURRENCY_detail" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme une devise. Exemple : {1}"
      , "javax.faces.converter.NumberConverter.PERCENT" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme un pourcentage."
      , "javax.faces.converter.NumberConverter.PERCENT_detail" : "{2} : '{0}' n'a pu \u00eatre interpr\u00e9t\u00e9 comme un pourcentage. Exemple : {1}"
      , "javax.faces.converter.NumberConverter.NUMBER" : "{2}: '{0}' n'est pas un nombre."
      , "javax.faces.converter.NumberConverter.NUMBER_detail" : "{2}: '{0}' n'est pas un nombre. Exemple : {1}"
      , "javax.faces.converter.NumberConverter.PATTERN" : "{2}: '{0}' n'est pas un mod\u00e8le de nombre."
      , "javax.faces.converter.NumberConverter.PATTERN_detail" : "{2}: '{0}' n'est pas un mod\u00e8le de nombre. Exemple : {1}"
      , "javax.faces.converter.ShortConverter.SHORT" : "{2} : '{0}' doit \u00eatre un nombre d\u00e9cimal compos\u00e9 d'un ou plusieurs chiffres."
      , "javax.faces.converter.ShortConverter.SHORT_detail" : "{2} : '{0}' doit \u00eatre un nombre compris entre -32768 et 32767. Exemple : {1}"
      , "javax.faces.converter.STRING" : "{1} : Impossible de convertir '{0}' en cha\u00eene."
      // validators
      , "javax.faces.validator.NOT_IN_RANGE" : "Erreur de validation : l'attribut sp\u00e9cifi\u00e9 n'est pas compris entre les valeurs attendues de {0} et de {1}."
      , "javax.faces.validator.DoubleRangeValidator.MAXIMUM" : "{1} : Erreur de validation : la valeur est sup\u00e9rieure au maximum autoris\u00e9 de '{0}'"
      , "javax.faces.validator.DoubleRangeValidator.MINIMUM" : "{1} : Erreur de validation : la valeur est inf\u00e9rieure au minimum autoris\u00e9 de '{0}'"
      , "javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE" : "{2} : Erreur de validation : l'attribut sp\u00e9cifi\u00e9 n'est pas compris entre les valeurs attendues de {0} et de {1}."
      , "javax.faces.validator.DoubleRangeValidator.TYPE" : "{0} : Erreur de validation : la valeur n'est pas du bon type."
      , "javax.faces.validator.LengthValidator.MAXIMUM" : "{1} : Erreur de validation : la valeur est sup\u00e9rieure au maximum autoris\u00e9 de '{0}'"
      , "javax.faces.validator.LengthValidator.MINIMUM" : "{1} : Erreur de validation : la valeur est inf\u00e9rieure au minimum autoris\u00e9 de '{0}'"
      , "javax.faces.validator.LongRangeValidator.MAXIMUM" : "{1} : Erreur de validation : la valeur est sup\u00e9rieure au maximum autoris\u00e9 de '{0}'"
      , "javax.faces.validator.LongRangeValidator.MINIMUM" : "{1} : Erreur de validation : la valeur est inf\u00e9rieure au minimum autoris\u00e9 de '{0}'"
      , "javax.faces.validator.LongRangeValidator.NOT_IN_RANGE" : "{2} : Erreur de validation : l'attribut sp\u00e9cifi\u00e9 n'est pas compris entre les valeurs attendues de {0} et de {1}."
      , "javax.faces.validator.LongRangeValidator.TYPE" : "{0} : Erreur de validation : la valeur n'est pas du bon type."
      , "javax.faces.validator.RegexValidator.NOT_MATCHED" : "{1} : Erreur de validation : la valeur ne correspond pas au mod\u00e8le '{0}'"
      , "javax.faces.validator.BeanValidator.MESSAGE" : "{1} : {0}"
   }
};
```

### German

```js
PrimeFaces.locales ['de'] = {
    closeText: 'Schließen',
    prevText: 'Zurück',
    nextText: 'Weiter',
    monthNames: ['Januar', 'Februar', 'März', 'April', 'Mai', 'Juni', 'Juli', 'August', 'September', 'Oktober', 'November', 'Dezember' ],
    monthNamesShort: ['Jan', 'Feb', 'Mär', 'Apr', 'Mai', 'Jun', 'Jul', 'Aug', 'Sep', 'Okt', 'Nov', 'Dez' ],
    dayNames: ['Sonntag', 'Montag', 'Dienstag', 'Mittwoch', 'Donnerstag', 'Freitag', 'Samstag'],
    dayNamesShort: ['Son', 'Mon', 'Die', 'Mit', 'Don', 'Fre', 'Sam'],
    dayNamesMin: ['S', 'M', 'D', 'M ', 'D', 'F ', 'S'],
    weekHeader: 'Woche',
    weekNumberTitle: 'W',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix:'',
    timeOnlyTitle: 'Nur Zeit',
    timeText: 'Zeit',
    hourText: 'Stunde',
    minuteText: 'Minute',
    secondText: 'Sekunde',
    currentText: 'Aktuelles Datum',
    ampm: false,
    year: 'Jahr',
    month: 'Monat',
    week: 'Woche',
    day: 'Tag',
    list: 'Agenda',
    allDayText: 'Ganzer Tag',
    moreLinkText: 'Mehr...',
    noEventsText: 'Keine Einträge',
    today: 'Heute',
    clear: 'Löschen',
    aria: {
        'paginator.PAGE': 'Seite {0}',
        'calendar.BUTTON': 'Kalender anzeigen',
        'datatable.sort.ASC': 'Spalten aufsteigend sortieren',
        'datatable.sort.DESC': 'Spalten absteigend sortieren',
        'columntoggler.CLOSE': 'Schließen',
        'overlaypanel.CLOSE': 'Schließen'
    },
    messages: {  //optional for Client Side Validation
        'javax.faces.component.UIInput.REQUIRED': '{0}: Eingabe erforderlich.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' muss eine Zahl mit einer oder mehr Ziffern sein.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' muss eine Zahl zwischen -2147483648 und 2147483647 sein. Beispiel: {1}',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' muss eine Zahl mit einer oder mehr Ziffern sein.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' muss eine Zahl zwischen 4.9E-324 und 7976931348623157E308 sein. Beispiel: {1}',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' muss eine Dezimalzahl mit Vorzeichen sein.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' muss eine Dezimalzahl mit Vorzeichen sein, die aus Null oder mehr Ziffern besteht, gefolgt von Dezimalstellen nach einem Punkt. Beispiel: {1}',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' muss eine Zahl mit einer oder mehr Ziffern sein.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' muss eine Zahl mit einer oder mehr Ziffern sein. Beispiel: {1}',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' muss eine Zahl zwischen 0 und 255 sein.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' muss eine Zahl zwischen 0 und 255 sein. Beispiel: {1}',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' muss ein gültiges Zeichen sein.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' muss ein gültiges ASCII-Zeichen sein.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' muss eine Zahl mit einer oder mehr Ziffern sein',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' muss eine Zahl zwischen -32768 und 32767 sein. Beispiel: {1}',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' muss \'wahr\' oder \'falsch\' sein.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' muss \'wahr\' oder \'falsch\' sein.  Ein Wert der nicht \'wahr\' ist wird zu \'falsch\'.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Der Wert ist größer als das Maximum von \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Der Wert ist kleiner als das Minimum von \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Wert ist nicht innerhalb der Grenzen von {0} und {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Wert entsprecht nicht dem vorgegebenen Typ.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Der Wert ist größer als das erlaubte Maximum von \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Der Wert ist kleiner als das erlaubte Minimum von \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Attribute nicht innerhalb der Grenzen von {0} und {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Der Wert entspricht nicht dem erwarteten Typ.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' muss eine Zahl mit einer oder mehr Ziffern sein.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' muss eine Zahl zwischen 1.4E-45 und 3.4028235E38 sein. Beispiel: {1}',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' kann nicht als Datum interpretiert werden.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\' kann nicht als Datum interpretiert werden. Beispiel: {1}',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' kann nicht als Zeit interpretiert werden.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' kann nicht als Zeit interpretiert werden. Beispiel: {1}',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' kann nicht als Datum oder Zeit interpretiert werden.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' kann nicht als Datum oder Zeit interpretiert werden. Beispiel: {1}',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Ein \'pattern\' der \'type\' Attribute muss angegeben werden um den Wert \'{0}\' zu konvertieren.', 
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' kann nicht als Währung interpretiert werden.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' kann nicht als Währung interpretiert werden. Beispiel: {1}',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' kann nicht als Prozent interpretiert werden.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' kann nicht als Prozent interpretiert werden. Beispiel: {1}',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' kann nicht als Zahl interpretiert werden.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' kann nicht als Zahl interpretiert werden. Beispiel: {1}',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' kann nicht als Muster interpretiert werden.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' kann nicht als Muster interpretiert werden. Beispiel: {1}',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Die Länge ist kleiner als das Minimum von \'{0}\'.',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: die Länge ist größer als das Maximum von \'{0}\'.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Ein regulärer Ausdruck darf nicht leer sein.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Ein regulärer Ausdruck darf nicht leer sein.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Das Muster stimmt nicht überein.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Das Muster \'{0}\' des regulären Ausdruck stimmt nicht überein.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Fehler im regulären Ausdruck.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Fehler im regulären Ausdruck, \'{0}\'.',
        //optional for bean validation integration in client side validation
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'Muss falsch sein',
        'javax.validation.constraints.AssertTrue.message': 'Muss wahr sein',
        'javax.validation.constraints.DecimalMax.message': 'Muss kleiner oder gleich {0} sein',
        'javax.validation.constraints.DecimalMin.message': 'Muss größer oder gleich {0} sein',
        'javax.validation.constraints.Digits.message': 'Zahl außerhalb der Grenzen. (<{0} Ziffern>.<{1} Ziffern> möglich)',
        'javax.validation.constraints.Future.message': 'Muss in der Zukunft liegen',
        'javax.validation.constraints.Max.message': 'Muss kleiner oder gleich {0} sein',
        'javax.validation.constraints.Min.message': 'Muss größer oder gleich {0} sein',
        'javax.validation.constraints.NotNull.message': 'darf nicht Null sein',
        'javax.validation.constraints.Null.message': 'Muss Null sein',
        'javax.validation.constraints.Past.message': 'Muss in der Vergangenheit liegen',
        'javax.validation.constraints.Pattern.message': 'Muss gleich "{0}" sein',
        'javax.validation.constraints.Size.message': 'Größe muss zwischen {0} und {1} liegen'
    }
};
```

### Greek

```js
PrimeFaces.locales['el'] = {
    closeText: 'Κλείσιμο',
    prevText: 'Προηγούμενο',
    nextText: 'Επόμενο',
    monthNames: ['Ιανουάριος', 'Φεβρουάριος', 'Μάρτιος', 'Απρίλιος', 'Μάϊος', 'Ιούνιος', 'Ιούλιος', 'Άυγουστος', 'Σεπτέμβιος', 'Οκτώβριος', 'Νοέμβριος', 'Δεκέμβριος'],
    monthNamesShort: ['Ιαν', 'Φεβ', 'Μαρ', 'Απρ', 'Μαι', 'Ιουν', 'Ιουλ', 'Αυγ', 'Σεπ', 'Οκτ', 'Νοε', 'Δεκ'],
    dayNames: ['Κυριακή', 'Δευτέρα', 'Τρίτη', 'Τετάρτη', 'Πέμπτη', 'Παρασκευή', 'Σάββατο'],
    dayNamesShort: ['Κυρ', 'Δευ', 'Τρι', 'Τετ', 'Πεμ', 'Παρ', 'Σαβ'],
    dayNamesMin: ['Κ', 'Δ', 'Τρ', 'Τε', 'Πε', 'Πα', 'Σ'],
    weekHeader: 'Εβδ',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Επιλογή Ώρας',
    timeText: 'Χρόνος',
    hourText: 'Ώρα',
    minuteText: 'Λεπτό',
    secondText: 'Δευτερόλεπτο',
    currentText: 'Σημερινή Ημερομηνία',
    ampm: false,
    month: 'Μήνας',
    week: 'Εβδομάδα',
    day: 'Ημέρα',
    allDayText: 'Όλη Μέρα',
    messages: {
        'javax.faces.component.UIInput.CONVERSION': '{0}: Παρουσιάστηκε σφάλμα μετατροπής.',
        'javax.faces.component.UIInput.REQUIRED': '{0}: Σφάλμα επικύρωσης. Η τιμή είναι απαραίτητη.',
        'javax.faces.component.UIInput.UPDATE': '{0}: Παρουσιάστηκε ένα σφάλμα κατά την επεξεργασία των πληροφοριών που υποβάλατε. ',
        'javax.faces.component.UISelectOne.INVALID': '{0}: Σφάλμα επικύρωσης. Η τιμή δεν είναι έγκυρη',
        'javax.faces.component.UISelectMany.INVALID': '{0}: Σφάλμα επικύρωσης. Η τιμή δεν είναι έγκυρη',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'\'{0}\'\' πρέπει να είναι ένας προσημασμένος δεκαδικός αριθμός.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'\'{0}\'\' πρέπει να είναι ένας προσημασμένος δεκαδικός αριθμός αποτελούμενος απο μηδέν ή περισσότερα ψηφία, τα οποία μπορεί να ακολουθούνται από ένα δεκαδικό σημείο και μέρος.  Παράδειγμα: {1} ',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός αποτελούμενος απο ένα ή περισσότερα ψηφία.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός αποτελούμενος απο ένα ή περισσότερα ψηφία. Παράδειγμα: {1} ',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'\'{0}\'\' πρέπει να είναι \'true\' ή \'false\'.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'\'{0}\'\' πρέπει να είναι \'true\' ή \'false\'.  Οποιαδήποτε τιμή εκτός από \'true\' θα εκτιμηθεί σε \'false\'.',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός μεταξύ -128 και 127.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός μεταξύ -128 και 127.  Παράδειγμα: {1} ',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'\'{0}\'\' πρέπει να είναι ένας έγκυρος χαρακτήρας.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'\'{0}\'\' πρέπει να είναι ένας έγκυρος ASCII χαρακτήρας.',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν ημερομηνία.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν ημερομηνία. Παράδειγμα: {1} ',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν ώρα.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν ώρα. Παράδειγμα: {1} ',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν ημερομηνία και ώρα.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν ημερομηνία και ώρα. Παράδειγμα: {1} ',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Πρέπει να έχει οριστεί το χαρακτηριστικό \'pattern\' ή \'type\' για να μετατραπεί η τιμή \'\'{0}\'\'.',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός αποτελούμενος από ένα ή περισσότερα ψηφία.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός μεταξύ 4.9E-324 και 1.7976931348623157E308  Παράδειγμα: {1} ',
        'javax.faces.converter.EnumConverter.ENUM': '{2}: \'\'{0}\'\' πρέπει να είναι μετατρέψιμο σε μία enum',
        'javax.faces.converter.EnumConverter.ENUM_detail': '{2}: \'\'{0}\'\' πρέπει να είναι μετατρέψιμο σε μία enum από την enum που περιλαμβάνει την σταθερά \'\'{1}\'\'.',
        'javax.faces.converter.EnumConverter.ENUM_NO_CLASS': '{1}: \'\'{0}\'\' πρέπει να είναι μετατρέψιμο σε μία enum από την enum, αλλα καμία enum κλάση δεν παρέχεται.',
        'javax.faces.converter.EnumConverter.ENUM_NO_CLASS_detail': '{1}: \'\'{0}\'\' πρέπει να είναι μετατρέψιμο σε μία enum από την enum, αλλα καμία enum κλάση δεν παρέχεται.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός αποτελούμενος από ένα ή περισσότερα ψηφία.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός μεταξύ 1.4E-45 και 3.4028235E38  Παράδειγμα: {1}',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός αποτελούμενος από ένα ή περισσότερα ψηφία.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός μεταξύ -2147483648 και 2147483647 Παράδειγμα: {1}',
        'javax.faces.converter.LongConverter.LONG': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός αποτελούμενος από ένα ή περισσότερα ψηφία.',
        'javax.faces.converter.LongConverter.LONG_detail': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός μεταξύ -9223372036854775808 και 9223372036854775807 Παράδειγμα: {1}',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν τιμή νομίσματος.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν τιμή νομίσματος. Παράδειγμα: {1}',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν ποσοστό.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'\'{0}\'\' δεν μπορεί να ερμηνευτεί σαν ποσοστό. Παράδειγμα: {1}',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'\'{0}\'\' δεν είναι αριθμός.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'\'{0}\'\' δεν είναι αριθμός. Παράδειγμα: {1}',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'\'{0}\'\' δεν είναι ένα αριθμητικό μοτίβο.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'\'{0}\'\' δεν είναι ένα αριθμητικό μοτίβο. Παράδειγμα: {1}',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός αποτελούμενος από ένα ή περισσότερα ψηφία.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'\'{0}\'\' πρέπει να είναι ένας αριθμός μεταξύ -32768 και 32767 Παράδειγμα: {1}',
        'javax.faces.converter.STRING': '{1}: Αδυναμία μετατροπής του \'\'{0}\'\' σε αλφαριθμητικό.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Σφάλμα επικύρωσης: Η τιμή είναι μεγαλύτερη από το επιτρεπτό μέγιστο "{0}"',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Σφάλμα επικύρωσης: Η τιμή είναι μικρότερη από το επιτρεπτό ελάχιστο \'\'{0}\'\'',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Σφάλμα επικύρωσης: Το καθορισμένο χαρακτηριστικό δεν είναι μεταξύ των αναμενόμενων τιμών {0} και {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE': '{0}: Σφάλμα επικύρωσης: Η τιμή δεν είναι σωστού τύπου',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Σφάλμα επικύρωσης: Το μέγεθος είναι μεγαλύτερο από το επιτρεπτό μέγιστο \'\'{0}\'\'',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Σφάλμα επικύρωσης: Το μέγεθος είναι μικρότερο από το επιτρεπτό ελάχιστο \'\'{0}\'\'',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Σφάλμα επικύρωσης: Η τιμή είναι μεγαλύτερη από το επιτρεπτό μέγιστο \'\'{0}\'\'',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Σφάλμα επικύρωσης: Η τιμή είναι μικρότερη από το επιτρεπτό ελάχιστο \'\'{0}\'\'',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Σφάλμα επικύρωσης: Το καθορισμένο χαρακτηριστικό δεν είναι μεταξύ των αναμενόμενων τιμών {0} και {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE': '{0}: Σφάλμα επικύρωσης: Η τιμή δεν είναι σωστού τύπου.',
        'javax.faces.validator.NOT_IN_RANGE': 'Σφάλμα επικύρωσης: Το καθορισμένο χαρακτηριστικό δεν είναι μεταξύ των αναμενόμενων τιμών {0} και {1}.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Πρέπει να καθορίστεί ένα μοτίβο Κανονικών Εκφράσεων.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Πρέπει να καθοριστεί ένα μη κενό μοτίβο Κανονικών Εκφράσεων.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Το μοτίβο Κανονικών Εκφράσεων δεν ταιριάζει',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Το μοτίβο Κανονικών Εκφράσεων \'\'{0}\'\' δεν ταιριάζει',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Σφάλμα στην Κανονική Έκφραση.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Σφάλμα στην Κανονική Έκφραση, \'\'{0}\'\'',
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'πρέπει να είναι false',
        'javax.validation.constraints.AssertTrue.message': 'πρέπει να είναι true',
        'javax.validation.constraints.DecimalMax.message': 'πρέπει να είναι μικρότερο ${inclusive == true ? \'ή ίσο\' : \'\'} από {value}',
        'javax.validation.constraints.DecimalMin.message': 'πρέπει να είναι μεγαλύτερο ${inclusive == true ? \'ή ίσο\' : \'\'} από {value}',
        'javax.validation.constraints.Digits.message': 'αριθμιτική τιμή εκτός ορίων (<{integer} ψηφία>.<{fraction} ψηφία> η αναμενόμενη μορφή)',
        'javax.validation.constraints.Future.message': 'πρέπει να είναι στο μέλλον',
        'javax.validation.constraints.Max.message': 'πρέπει να είναι μικρότερο ή ίσο από {value}',
        'javax.validation.constraints.Min.message': 'πρέπει να είναι μεγαλύτερο ή ίσο από {value}',
        'javax.validation.constraints.NotNull.message': 'δεν μπορεί να είναι null',
        'javax.validation.constraints.Null.message': 'πρέπει να είναι null',
        'javax.validation.constraints.Past.message': 'πρέπει να είναι στο παρελθόν',
        'javax.validation.constraints.Pattern.message': 'πρέπει να ταιριάζει "{regexp}"',
        'javax.validation.constraints.Size.message': 'μέγεθος πρέπει να είναι μεταξύ {min} και {max}',
        'org.hibernate.validator.constraints.CreditCardNumber.message': 'μη έγκυρος αριθμός πιστωτικής κάρτας',
        'org.hibernate.validator.constraints.Currency.message': 'μη έγκυρο νόμισμα (πρέπει να είναι ένα από {value})',
        'org.hibernate.validator.constraints.EAN.message': 'μη έγκυρο {type} barcode',
        'org.hibernate.validator.constraints.Email.message': 'η διεύθυνση email δεν έχει σωστή μορφή',
        'org.hibernate.validator.constraints.Length.message': 'μέγεθος πρέπει να είναι μεταξύ {min} και {max}',
        'org.hibernate.validator.constraints.LuhnCheck.message': 'Το ψηφίο ελέγχου ${validatedValue} δεν είναι έγκυρο, το Luhn Modulo 10 άθροισμα ελέγχου απέτυχε',
        'org.hibernate.validator.constraints.Mod10Check.message': 'Το ψηφίο ελέγχου ${validatedValue} δεν είναι έγκυρο, το Modulo 10 άθροισμα ελέγχου απέτυχε',
        'org.hibernate.validator.constraints.Mod11Check.message': 'Το ψηφίο ελέγχου ${validatedValue} δεν είναι έγκυρο, το Modulo 11 άθροισμα ελέγχου απέτυχε',
        'org.hibernate.validator.constraints.ModCheck.message': 'Το ψηφίο ελέγχου ${validatedValue} δεν είναι έγκυρο, το ${modType} άθροισμα ελέγχου απέτυχε',
        'org.hibernate.validator.constraints.NotBlank.message': 'δεν μπορεί να είναι κενό',
        'org.hibernate.validator.constraints.NotEmpty.message': 'δεν μπορεί να είναι κενό',
        'org.hibernate.validator.constraints.ParametersScriptAssert.message': 'η script έκφραση "{script}" δεν εκτιμήθηκε σε true',
        'org.hibernate.validator.constraints.Range.message': 'πρέπει να είναι μεταξύ {min} και {max}',
        'org.hibernate.validator.constraints.SafeHtml.message': 'μπορεί να περιέχει μη ασφαλές html περιεχόμενο',
        'org.hibernate.validator.constraints.ScriptAssert.message': 'η script έκφραση "{script}" δεν εκτιμήθηκε σε true',
        'org.hibernate.validator.constraints.URL.message': 'πρέπει να είναι ένα έγκυρο URL',
        'org.hibernate.validator.constraints.br.CNPJ.message': 'Μη έγκυρος εταιρικός αριθμός μητρώου φορολογουμένου Βραζιλίας (CNPJ)',
        'org.hibernate.validator.constraints.br.CPF.message': 'Μη έγκυρος προσωπικός αριθμός μητρώου φορολογουμένου Βραζιλίας (CPF)',
        'org.hibernate.validator.constraints.br.TituloEleitoral.message': 'Μη έγκυρος Αριθμός Ταυτοποίησης Ψηφοφόρου Βραζιλίας',
        'org.hibernate.validator.constraints.pl.REGON.message': 'Μη έγκυρος Αριθμός Ταυτοποίησης Φορολογουμένου Πολωνίας (REGON)',
        'org.hibernate.validator.constraints.pl.NIP.message': 'Μη έγκυρος Αριθμός Ταυτοποίησης ΦΠΑ (NIP)',
        'org.hibernate.validator.constraints.pl.PESEL.message': 'Μη έγκυρος Εθνικός Αριθμός Ταυτοποίησης Πολωνίας (PESEL)'
    }
};
```

### Hebrew

```js
PrimeFaces.locales ['he'] = {
    closeText: 'סגור',
    prevText: 'הקודם',
    nextText: 'הבא',
    monthNames: ['ינואר','פברואר','מרץ','אפריל','מאי','יוני',
    'יולי','אוגוסט','ספטמבר','אוקטובר','נובמבר','דצמבר'],
    monthNamesShort: ['1','2','3','4','5','6',
    '7','8','9','10','11','12'],
    dayNames: ['ראשון','שני','שלישי','רביעי','חמישי','שישי','שבת'],
    dayNamesShort: ['א\'','ב\'','ג\'','ד\'','ה\'','ו\'','שבת'],
    dayNamesMin: ['א\'','ב\'','ג\'','ד\'','ה\'','ו\'','שבת'],
    weekHeader: 'שבוע',
    firstDay: 0,
    isRTL: true,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'זמן בלבד',
    timeText: 'זמן',
    hourText: 'שעה',
    minuteText: 'דקה',
    secondText: 'שניה',
    currentText: 'היום',
    ampm: false,
    month: 'חודש',
    week: 'שבוע',
    day: 'יום',
    allDayText: 'כל היום'
};
```

### Hungarian

```js
PrimeFaces.locales['hu']= {
    closeText: 'Bezárás',
    prevText: 'Előző',
    nextText: 'Következő',
    monthNames: ['Január', 'Február', 'Március', 'Április', 'Május', 'Június', 'Július', 'Augusztus', 'Szeptember', 'Október', 'November', 'December' ],
    monthNamesShort: ['Jan', 'Febr', 'Márc', 'Ápr', 'Máj', 'Jún', 'Júl', 'Aug', 'Szept', 'Okt', 'Nov', 'Dec'],
    dayNames: ['Vasárnap', 'Hétfő', 'Kedd', 'Szerda', 'Csütörtök', 'Péntek', 'Szombat'],
    dayNamesShort: ['Vas', 'H', 'K', 'Sze', 'Csüt', 'P', 'Szo'],
    dayNamesMin: ['V', 'H', 'K', 'Sze ', 'Cs', 'P ', 'Szo'],
    weekHeader: 'Hét',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: true,
    yearSuffix:'.',
    timeOnlyTitle: 'Csak óra',
    timeText: 'Időpont',
    hourText: 'Óra',
    minuteText: 'Perc',
    secondText: 'Másodperc',
    currentText: 'Ma',
    ampm: false,
    month: 'Hónap',
    week: 'Hét',
    day: 'Nap',
    allDayText: 'Egész nap'
};
```

### Italian

```js
PrimeFaces.locales ['it'] = {
    closeText: 'Chiudi',
    prevText: 'Precedente',
    nextText: 'Successivo',
    monthNames: ['Gennaio', 'Febbraio', 'Marzo', 'Aprile', 'Maggio', 'Giugno', 'Luglio', 'Agosto', 'Settembre', 'Ottobre', 'Novembre', 'Dicembre'],
    monthNamesShort: ['Gen', 'Feb', 'Mar', 'Apr', 'Mag', 'Giu', 'Lug', 'Ago', 'Set', 'Ott', 'Nov', 'Dic'],
    dayNames: ['Domenica', 'Lunedì', 'Martedì', 'Mercoledì', 'Giovedì', 'Venerdì', 'Sabato'],
    dayNamesShort: ['Dom', 'Lun', 'Mar', 'Mer', 'Gio', 'Ven', 'Sab'],
    dayNamesMin: ['D', 'L', 'M', 'M ', 'G', 'V ', 'S'],
    weekHeader: 'Sett',
    weekNumberTitle: 'S',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Solo orario',
    timeText: 'Orario',
    hourText: 'Ore',
    minuteText: 'Minuti',
    secondText: 'Secondi',
    currentText: 'Oggi',
    ampm: false,
    year: 'Anno',
    month: 'Mese',
    week: 'Settimana',
    day: 'Giorno',
    list: 'Agenda',
    allDayText: 'Tutto il giorno',
    moreLinkText: 'Altro...',
    noEventsText: 'Nessun evento',
    today: 'Oggi',
    clear: 'Pulisci',
    aria: {
        'paginator.PAGE': 'Pagina {0}',
        'calendar.BUTTON': 'Mostra calendario',
        'datatable.sort.ASC': 'attiva per ordinare la colonna in senso crescente',
        'datatable.sort.DESC': 'attiva per ordinare la colonna in senso descrescente',
        'columntoggler.CLOSE': 'Chiudi',
        'overlaypanel.CLOSE': 'Chiudi'
    },
    messages: {  //optional for Client Side Validation
        'javax.faces.component.UIInput.REQUIRED': '{0}: Errore di validazione: Valore obbligatorio.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' dev\'essere un numero costituito da uno o più cifre.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' dev\'essere un numero compreso tra -2147483648 e 2147483647. Esempio: {1}.',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' dev\'essere un numero costituito da uno o più cifre.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' dev\'essere un numero compreso tra 4.9E-324 e 1.7976931348623157E308. Esempio: {1}.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' dev\'essere un numero decimale con segno.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' dev\'essere un numero decimale con segno costituito da zero o più cifre, eventualmente seguito dalla virgola e da una parte frazionaria. Esempio: {1}.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' dev\'essere un numero costituito da una o più cifre.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' dev\'essere un numero costituito da una o più cifre. Esempio: {1}.',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' dev\'essere un numero compreso tra 0 e 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' dev\'essere un numero compreso tra 0 e 255. Esempio: {1}.',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' dev\'essere un carattere valido.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' dev\'essere un carattere ASCII.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' dev\'essere un numero costituito da una o più cifre.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' dev\'essere un numero compreso tra -32768 e 32767. Esempio: {1}.',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' dev\'essere \'vero\' o \'falso\'.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' dev\'essere \'vero\' o \'falso\'. Qualunque altro valore diverso da \'vero\' verrà valutato come \'falso\'.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Errore di validazione: Il valore è maggiore del massimo valore consentito di \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Errore di validazione: Il valore è minore del minimo valore consentito di \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Errore di validazione: Il valore specificato non è compreso nell\'intervallo previsto tra {0} e {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Errore di validazione: Il valore non è del tipo corretto.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Errore di validazione: Il valore è maggiore del massimo consentito di \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Errore di validazione: Il valore è minore del minimo consentito di \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Errore di validazione: Il valore specificato non è compreso nell\'intervallo previsto tra {0} e {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Errore di validazione: Il valore non è del tipo corretto.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' dev\'essere un numero costituito da una o più cifre.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' dev\'essere un numero compreso tra 1.4E-45 e 3.4028235E38. Esempio: {1}.',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: non è stato possibile interpretare \'{0}\' come una data.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: non è stato possibile interpretare \'{0}\' come una data. Esempio: {1}.',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: non è stato possibile interpretare \'{0}\' come un orario.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: non è stato possibile interpretare \'{0}\' come un orario. Esempio: {1}.',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: non è stato possibile interpretare \'{0}\' come una data ed un orario.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: non è stato possibile interpretare \'{0}\' come una data ed un orario. Esempio: {1}.',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Almeno uno degli attributi \'pattern\' o \'type\' dev\'essere specificato per convertire il valore \'{0}\'.',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: non è stato possibile interpretare \'{0}\' come un valore monetario.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: non è stato possibile interpretare \'{0}\' come un valore monetario. Esempio: {1}.',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: non è stato possibile interpretare \'{0}\' come una percentuale.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: non è stato possibile interpretare \'{0}\' come una percentuale. Esempio: {1}.',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: non è stato possibile interpretare \'{0}\' come un numero.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: non è stato possibile interpretare \'{0}\' come un numero. Esempio: {1}.',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: non è stato possibile interpretare \'{0}\' come un pattern numerico.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: non è stato possibile interpretare \'{0}\' come un pattern numerico. Esempio: {1}.',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Errore di validazione: La lunghezza è minore del minimo consentito di \'{0}\'.',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Validation Error: La lunghezza è maggiore del massimo consentito di \'{0}\'.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'L\'espressione regolare dev\'essere impostata.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Il pattern di espressione regolare dev\'essere impostato ad un valore non vuoto.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Mancata corrispondenza dell\'espressione regolare.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'L\'espressione regolare \'{0}\' non è stata soddisfatta.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Errore nell\'espressione regolare.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Errore nell\'espressione regolare, \'{0}\'.',
        //optional for bean validation integration in client side validation
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'dev\'essere falso.',
        'javax.validation.constraints.AssertTrue.message': 'dev\'essere vero.',
        'javax.validation.constraints.DecimalMax.message': 'dev\'essere minore o uguale a {0}.',
        'javax.validation.constraints.DecimalMin.message': 'dev\'essere maggiore o uguale a {0}.',
        'javax.validation.constraints.Digits.message': 'valore numerico fuori intervallo (numero di cifre previste compreso tra {0} e {1}).',
        'javax.validation.constraints.Future.message': 'dev\'essere nel futuro.',
        'javax.validation.constraints.Max.message': 'dev\'essere minore o uguale a {0}.',
        'javax.validation.constraints.Min.message': 'dev\'essere maggiore o uguale a {0}.',
        'javax.validation.constraints.NotNull.message': 'non può essere nullo.',
        'javax.validation.constraints.Null.message': 'dev\'essere nullo.',
        'javax.validation.constraints.Past.message': 'dev\'essere nel passato.',
        'javax.validation.constraints.Pattern.message': 'deve soddisfare l\'espressione "{0}".',
        'javax.validation.constraints.Size.message': 'la dimensione dev\'essere compresa tra {0} e {1}.'
    }
};
```

### Latvian
```js
PrimeFaces.locales ['lv'] = {
    closeText: 'Aizvērt',
    prevText: 'Iepriekšējais',
    nextText: 'Nākošais',
    monthNames: ['Janvāris', 'Februāris', 'Marts', 'Aprīlis', 'Maijs', 'Jūnijs', 'Jūlijs', 'Augusts', 'Septembris', 'Oktobris', 'Novembris', 'Decembris' ],
    monthNamesShort: ['Jan', 'Feb', 'Mar', 'Apr', 'Mai', 'Jūn', 'Jūl', 'Aug', 'Sep', 'Okt', 'Nov', 'Dec' ],
    dayNames: ['Svētdiena', 'Pirmdiena', 'Otrdiena', 'Trešdiena', 'Ceturtdiena', 'Piektdiena', 'Sestdiena'],
    dayNamesShort: ['Svē', 'Pirm', 'Otr', 'Tre', 'Cet', 'Pie', 'Ses'],
    dayNamesMin: ['Sv', 'P', 'O', 'T ', 'C', 'P ', 'S'],
    weekHeader: 'Nedēļa',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix:'',
    timeOnlyTitle: 'Tikai laiks',
    timeText: 'Laiks',
    hourText: 'Stunda',
    minuteText: 'Minūte',
    secondText: 'Sekunde',
    currentText: 'Šodiena',
    ampm: false,
    month: 'Mēnesis',
    week: 'Nedēļa',
    day: 'Diena',
    allDayText: 'Visa Diena'
    moreLinkText: 'Vairāk...',
    noEventsText: 'Nav notikumu',
    today: 'Šodiena',
    clear: 'Notīrīt',
    aria: {
        'paginator.PAGE': 'Lapa {0}',
        'calendar.BUTTON': 'Rādīt kalendāru',
        'datatable.sort.ASC': 'aktivizēt, lai kārtotu kolonnu augošā secībā',
        'datatable.sort.DESC': 'aktivizēt, lai kārtotu kolonnu dilstošā secībā',
        'columntoggler.CLOSE': 'Aizvērt',
        'overlaypanel.CLOSE': 'Aizvērt'
    },
    messages: {  //optional for Client Side Validation
        'javax.faces.component.UIInput.REQUIRED': '{0}: Validācijas kļūda: nepieciešama vērtība.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' jābūt skaitlim, kas sastāv no viena vai vairākiem cipariem.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' jābūt skaitlim no -2147483648 līdz 2147483647. Piemērs: {1}.',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' jābūt skaitlim, kas sastāv no viena vai vairākiem cipariem.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' jābūt skaitlim starp 4.9E-324 un 1.7976931348623157E308. Piemērs: {1}.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' jābūt decimāldaļskaitlim ar zīmi.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' jābūt decimāldaļskaitlim ar zīmi, kas sastāv no nulles vai vairāk cipariem, aiz kura var būt komats un decimāldaļa. Piemērs: {1}.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' jābūt skaitlim, kas sastāv no viena vai vairākiem cipariem.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' jābūt skaitlim, kas sastāv no viena vai vairākiem cipariem. Piemērs: {1}.',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' jābūt skaitlim no 0 līdz 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' jābūt skaitlim no 0 līdz 255. Piemērs: {1}.',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' jābūt derīgai rakstzīmei.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' jābūt derīgai ASCII rakstzīmei.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' jābūt skaitlim, kas sastāv no viena vai vairākiem cipariem.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' jābūt skaitlim no -32768 līdz 32767. Piemērs: {1}.',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' jābūt \'true\' vai \'false\'.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' jābūt \'true\' vai \'false\'. Jebkura vērtība, kas nav \'true\' tiks novērtēta kā \'false\'.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Validācijas kļūda: vērtība ir lielāka par pieļaujamo maksimālo vērtību \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Validācijas kļūda: vērtība ir mazāka par pieļaujamo minimālo vērtību \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Validācijas kļūda: norādītais atribūts nav starp paredzētajām vērtībām {0} un {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Validācijas kļūda: vērtības tips nav pareizs.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Validācijas kļūda: vērtība ir lielāka par pieļaujamo maksimālo vērtību \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Validācijas kļūda: vērtība ir mazāka par pieļaujamo minimālo vērtību \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Validācijas kļūda: norādītais atribūts nav starp paredzētajām vērtībām {0} un {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Validācijas kļūda: vērtības tips nav pareizs.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' jābūt skaitlim, kas sastāv no viena vai vairākiem cipariem.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' jābūt skaitlim starp 1.4E-45 un 3.4028235E38. Piemērs: {1}.',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' nevar saprast kā datumu.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\'nevar saprast kā datumu. Piemērs: {1}.',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' nevar saprast kā laiku.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' nevar saprast kā laiku. Piemērs: {1}.',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' nevar saprast kā datumu un laiku.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' nevar saprast kā datumu un laiku. Piemērs: {1}.',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Lai pārvērstu vērtību \'{0}\', ir jānorāda atribūts \'pattern\' vai \'type\'.',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' nevar saprast kā valūtas vērtību.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' nevar saprast kā valūtas vērtību. Piemērs: {1}.',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' nevar saprast kā procentu.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' nevar saprast kā procentu. Piemērs: {1}.',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' nevar saprast kā skaitli.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' nevar saprast kā skaitli. Piemērs: {1}.',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' nevar saprast kā skaitļu modeli.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' nevar saprast kā skaitļu modeli. Piemērs: {1}.',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Validācijas kļūda: garums ir mazāks par pieļaujamo minimālo vērtību \'{0}\'.',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Validācijas kļūda: garums ir lielāks par pieļaujamo maksimālo vērtību \'{0}\'.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Jāiestata regex modelis.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Ir jāiestata regex modelis uz vērtību, kas nav tukša.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Regex modelis neatbilst.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Regex modelis \'{0}\' neatbilst.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Kļūda regulārajā izteiksmē.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Kļūda regulārajā izteiksmē, \'{0}\'.',
        //optional for bean validation integration in client side validation
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'jābūt false.',
        'javax.validation.constraints.AssertTrue.message': 'jābūt true.',
        'javax.validation.constraints.DecimalMax.message': 'jābūt mazākam vai vienādam ar {0}.',
        'javax.validation.constraints.DecimalMin.message': 'jābūt lielākam vai vienādam ar {0}.',
        'javax.validation.constraints.Digits.message': 'skaitliskā vērtība ārpus robežām (paredzēts &lt;{0} cipari&gt;.&lt;{1} cipari&gt;).',
        'javax.validation.constraints.Future.message': 'jābūt nākotnē.',
        'javax.validation.constraints.Max.message': 'jābūt mazākam vai vienādam ar {0}.',
        'javax.validation.constraints.Min.message': 'jābūt lielākam vai vienādam ar {0}.',
        'javax.validation.constraints.NotNull.message': 'nedrīkst būt Null.',
        'javax.validation.constraints.Null.message': 'jābūt Null.',
        'javax.validation.constraints.Past.message': 'jābūt pagātnē.',
        'javax.validation.constraints.Pattern.message': 'jāatbilst "{0}".',
        'javax.validation.constraints.Size.message': 'lielumam jābūt starp {0} un {1}.'
    }
};
```

### Polish

```js
PrimeFaces.locales['pl'] = {
    closeText: 'Zamknij',
    prevText: 'Poprzedni',
    nextText: 'Następny',
    monthNames: ['Styczeń','Luty','Marzec','Kwiecień','Maj','Czerwiec','Lipiec','Sierpień','Wrzesień','Październik','Listopad','Grudzień'],
    monthNamesShort: ['Sty','Lut','Mar','Kwi','Maj','Cze', 'Lip','Sie','Wrz','Paź','Lis','Gru'],
    dayNames: ['Niedziela','Poniedziałek','Wtorek','Środa','Czwartek','Piątek','Sobota'],
    dayNamesShort: ['Nie','Pon','Wt','Śr','Czw','Pt','So'],
    dayNamesMin: ['N','P','W','Ś','Cz','P','S'],
    weekHeader: 'Tydzień',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: 'r',
    timeOnlyTitle: 'Tylko czas',
    timeText: 'Czas',
    hourText: 'Godzina',
    minuteText: 'Minuta',
    secondText: 'Sekunda',
    currentText: 'Teraz',
    ampm: false,
    month: 'Miesiąc',
    week: 'Tydzień',
    day: 'Dzień',
    allDayText : 'Cały dzień',
    aria: {
        'paginator.PAGE': 'Strona {0}',
        'calendar.BUTTON': 'Pokaż kalendarz',
        'datatable.sort.ASC': 'Kliknij aby posortować kolumny rosnąco',
        'datatable.sort.DESC': 'Kliknij aby posortować kolumny malejąco',
        'columntoggler.CLOSE': 'Zamknij'
    }
};
```

### Portuguese

```js
PrimeFaces.locales['pt-pt'] = {
    closeText: 'Fechar',
    prevText: 'Anterior',
    nextText: 'Próximo',
    currentText: 'Hoje',
    monthNames: ['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'],
    monthNamesShort: ['Jan','Fev','Mar','Abr','Mai','Jun', 'Jul','Ago','Set','Out','Nov','Dez'],
    dayNames: ['Domingo','Segunda','Terça','Quarta','Quinta','Sexta','Sábado'],
    dayNamesShort: ['Dom','Seg','Ter','Qua','Qui','Sex','Sáb'],
    dayNamesMin: ['D','S','T','Q','Q','S','S'],
    weekHeader: 'Semana',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Só Horas',
    timeText: 'Horas',
    hourText: 'Hora',
    minuteText: 'Minuto',
    secondText: 'Segundo',
    ampm: false,
    month: 'Mês',
    week: 'Semana',
    day: 'Dia',
    allDayText : 'Todo Dia'
};
```

### Romanian

```js
PrimeFaces.locales ['ro'] = {
    closeText: 'Închide',
    prevText: 'Înapoi',
    nextText: 'Înainte',
    currentText: 'Astăzi',
    monthNames: ['Ianuarie', 'Februarie', 'Martie', 'Aprilie', 'Mai', 'Iunie', 'Iulie', 'August', 'Septembrie', 'Octombrie', 'Noiembrie', 'Decembrie'],
    monthNamesShort: ['Ian', 'Feb', 'Mar', 'Apr', 'Mai', 'Iun', 'Iul', 'Aug', 'Sep', 'Oct', 'Noi', 'Dec'],
    dayNames: ['Duminică', 'Luni', 'Marți', 'Miercuri', 'Joi', 'Vineri', 'Sâmbătă'],
    dayNamesShort: ['Dum', 'Lun', 'Mar', 'Mie', 'Joi', 'Vin', 'Sâm'],
    dayNamesMin: ['D', 'L', 'M', 'M', 'J', 'V', 'S'],
    weekHeader: 'Săptămâna',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Doar timp',
    timeText: 'Timp',
    hourText: 'Ora',
    minuteText: 'Minut',
    secondText: 'Secunde',
    ampm: false,
    month: 'Luna',
    week: 'Săptămâna',
    day: 'Zi',
    allDayText: 'Toată ziua',
    moreLinkText: 'Mai mult...',
    noEventsText: 'Fără Evenimente',
    aria: {
        'paginator.PAGE': 'Pagina {0}',
        'calendar.BUTTON': 'Afișează Calendarul',
        'datatable.sort.ASC': 'activează pentru a sorta coloana crescător',
        'datatable.sort.DESC': 'activează pentru a sorta coloana descrescător',
        'columntoggler.CLOSE': 'Închide',
        'overlaypanel.CLOSE': 'Închide'
    },
    messages: {
        'javax.faces.component.UIInput.REQUIRED': '{0}: Eroare de validare: Valoarea este obligatorie.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' trebuie să fie un număr format din una sau mai multe cifre.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' trebuie să fie un număr între -2147483648 și 2147483647. Exemplu: {1}.',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' trebuie să fie un număr format din una sau mai multe cifre.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' trebuie să fie un număr între 4.9E-324 și 1.7976931348623157E308. Exemplu: {1}.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' trebuie să fie un număr zecimal cu semn.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' trebuie să fie un număr zecimal cu semn format din zero sau mai multe cifre, care poate fi urmat de un punct zecimal și o fracție. Exemplu: {1}.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' trebuie să fie un număr format din una sau mai multe cifre.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' trebuie să fie un număr format din una sau mai multe cifre. Exemplu: {1}.',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' trebuie să fie un număr între 0 și 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' trebuie să fie un număr între 0 și 255. Exemplu: {1}.',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' trebuie să fie un caracter valid.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' trebuie să fie un caracter ASCII valid.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' trebuie să fie un număr format din una sau mai multe cifre.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' trebuie să fie un număr între -32768 și 32767. Exemplu: {1}.',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' trebuie să fie adevărat sau false.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' trebuie să fie adevărat sau false. Orice altă valoare diferită de adevărat va trece în fals.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Eroare de validare: Valoarea este mai mare decât maximul admisibil de \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Eroare de validare: Valoarea este mai mică decât minimul admisibil de \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Eroare de validare: Atributul specificat nu se încadrează între valorile așteptate de {0} și {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Eroare de validare: Tipul valorii este greșit.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Eroare de validare: Valoarea este mai mare decât maximul admisibil de \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Eroare de validare: Valoarea este mai mică decât minimul admisibil de \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Eroare de validare: Atributul specificat nu se încadrează între valorile așteptate de {0} și {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Eroare de validare: Tipul valorii este greșit.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' trebuie să fie un număr format din una sau mai multe cifre.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' trebuie să fie un număr între 1.4E-45 și 3.4028235E38. Exemplu: {1}.',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' nu a putut fi înțeles ca o dată.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\' nu a putut fi înțeles ca o dată. Exemplu: {1}.',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' nu a putut fi înțeles ca un timp.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' nu a putut fi înțeles ca un timp. Exemplu: {1}.',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' nu a putut fi înțeles ca o dată și timp.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' nu a putut fi înțeles ca o dată și timp. Exemplu: {1}.',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Trebuie specificat un atribut \'pattern\' sau \'type\' pentru a converti valoarea \'{0}\'.',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' nu a putut fi înțeles ca o valută.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' nu a putut fi înțeles ca o valută. Exemplu: {1}.',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' nu a putut fi înțeles ca un procent.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' nu a putut fi înțeles ca un procent. Exemplu: {1}.',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' nu poate fi înțeles ca un număr.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' nu poate fi înțeles ca un număr. Exemplu: {1}.',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' nu poate fi înțeles ca un șablon numeric.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' nu poate fi înțeles ca un șablon numeric. Exemplu: {1}.',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Eroare de validare: Lungimea este mai mică decât minimul admisibil de \'{0}\'.',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Eroare de validare: Lungimea este mai mare decât maximul admisibil de \'{0}\'.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Modelul Regex trebuie setată.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Modelul Regex trebuie setată pentru o valoare ce nu poate fi goală.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Modelul Regex nu se potrivește.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Modelul regex \'{0}\' nu se potrivește.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Eroare la expresia regulată.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Eroare la expresia regulată, \'{0}\'.',
        //optional for bean validation integration in client side validation
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'trebuie să fie fals.',
        'javax.validation.constraints.AssertTrue.message': 'trebuie să fie adevărat.',
        'javax.validation.constraints.DecimalMax.message': 'trebuie să fie mai mic sau egal cu {0}.',
        'javax.validation.constraints.DecimalMin.message': 'trebuie să fie mai mare sau egal cu {0}.',
        'javax.validation.constraints.Digits.message': 'valoare numerică în afara limitelor (&lt;{0} digits>.&lt;{1} digits> expected).',
        'javax.validation.constraints.Future.message': 'trebuie să fie în viitor.',
        'javax.validation.constraints.Max.message': 'trebuie să fie mai mic sau egal cu {0}.',
        'javax.validation.constraints.Min.message': 'trebuie să fie mai mare sau egal cu {0}.',
        'javax.validation.constraints.NotNull.message': 'poate să nu fie nul.',
        'javax.validation.constraints.Null.message': 'trebuie să fie nul.',
        'javax.validation.constraints.Past.message': 'trebuie să fie în trecut.',
        'javax.validation.constraints.Pattern.message': 'trebuie să se potrivească cu "{0}".',
        'javax.validation.constraints.Size.message': 'dimensiunea trebuie să fie între {0} și {1}.'
    }
};
```

### Russian

```js
PrimeFaces.locales ['ru'] = {
    closeText: 'Закрыть',
    prevText: 'Назад',
    nextText: 'Вперёд',
    monthNames: ['Январь', 'Февраль' , 'Март' , 'Апрель' , 'Май' , 'Июнь' , 'Июль' , 'Август' , 'Сентябрь','Октябрь','Ноябрь','Декабрь' ],
    monthNamesShort: ['Янв', 'Фев', 'Мар', 'Апр', 'Май', 'Июн', 'Июл', 'Авг', 'Сен', 'Окт', 'Ноя', 'Дек' ],
    dayNames: ['Воскресенье', 'Понедельник', 'Вторник', 'Среда', 'Четверг', 'Пятница', 'Субота'],
    dayNamesShort: ['Воск','Пон' , 'Вт' , 'Ср' , 'Четв' , 'Пят' , 'Суб'],
    dayNamesMin: ['В', 'П', 'Вт', 'С ', 'Ч', 'П ', 'Сб'],
    weekHeader: 'Неделя',
    weekNumberTitle: 'Н',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix:'',
    timeOnlyTitle: 'Только время',
    timeText: 'Время',
    hourText: 'Час',
    minuteText: 'Минута',
    secondText: 'Секунда',
    currentText: 'Сегодня',
    ampm: false,
    month: 'Месяц',
    week: 'Неделя',
    day: 'День',
    list: 'Содержание',
    allDayText: 'Весь день',
    moreLinkText: 'Ещё...',
    noEventsText: 'Ничего нет',
    today: 'Сегодня',
    clear: 'Очистить',
    aria: {
        'paginator.PAGE': 'Страница {0}',
        'calendar.BUTTON': 'Отобразить календарь',
        'datatable.sort.ASC': 'Сортировка столбца по возрастанию',
        'datatable.sort.DESC': 'Сортировка столбца по убыванию',
        'columntoggler.CLOSE': 'Закрыть',
        'overlaypanel.CLOSE': 'Закрыть'
    },
         messages: {  //Опционально для стороны клиента
        'javax.faces.component.UIInput.REQUIRED': '{0}: Ошибка проверки: Требуется значение.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' значение должно быть числом, состоящим из одной или нескольких цифр.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' значение должно быть числом между -2147483648 и 2147483647. Пример: {1}.',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' значение должно быть числом, состоящим из одной или нескольких цифр.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' значение должно быть числом между 4.9E-324 и 1.7976931348623157E308. Пример: {1}.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' значение должно быть десятичным числом.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' значение должно быть десятичным числом, состоящим из одной или нескольких цифр, которое может иметь десятичную часть. Пример: {1}.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' значение должно быть числом, состоящим из одной или нескольких цифр.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' значение должно быть числом, состоящим из одной или нескольких цифр. Пример: {1}.',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' значение должно быть числом между 0 и 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' значение должно быть числом между 0 и 255. Пример: {1}.',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' значение должно быть символом.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' значение должно быть символом ASCII кода.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' значение должно быть числом, состоящим из одной или нескольких цифр.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' значение должно быть числом между -32768 и 32767. Пример: {1}.',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' значение должно быть \'true\' или \'false\'.',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' значение должно быть \'true\' или \'false\'.  Значение не относящееся к \'true\' будет предопределено к \'false\'.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Ошибка проверки: Значение больше допустимого максимума \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Ошибка проверки: Значение меньше допустимого минимума \'{0}\'.',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Ошибка проверки: указанный атрибут не находится между ожидаемыми значениями {0} и {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Ошибка проверки: Значение неправильного типа.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Ошибка проверки: Значение больше допустимого максимума \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Ошибка проверки: Значение меньше допустимого минимума \'{0}\'.',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Ошибка проверки: указанный атрибут не находится между ожидаемыми значениями {0} и {1}.',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Ошибка проверки: Значение неправильного типа.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' значение должно быть числом, состоящим из одной или нескольких цифр.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' значение должно быть числом между 1.4E-45 и 3.4028235E38  Пример: {1}.',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' значение не является типом Date.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\' значение не является типом Date. Пример: {1}.',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' значение не является типом Time.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' значение не является типом Time. Пример: {1}.',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' значение не является типом Date и Time.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' значение не является типом Date и Time. Пример: {1}.',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Атрибут \'pattern\' или \'type\' должен быть указан для преобразования значения \'{0}\'.',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' значение не является типом Currency.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' значение не является типом Currency. Пример: {1}.',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' значение не является типом Percentage.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' значение не является типом Percentage. Пример: {1}.',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' значение не является типом Number.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' значение не является типом Number. Пример: {1}.',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' значение не является моделью типа Number.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' значение не является моделью типа Number. Пример: {1}.',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Ошибка проверки: Значение меньше допустимого минимума \'{0}\'.',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Ошибка проверки: Значение больше допустимого максимума \'{0}\'.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Образец регулярного выражения должен быть установлен.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Образец регулярного выражения должен иметь непустое значение.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Образец регулярного выражения не найден.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Образец регулярного выражения \'{0}\' не найден.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Ошибка в регулярном выражении.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Ошибка в регулярном выражении, \'{0}\'.',
        //Опционально для стороны клиента 
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'Значение должно быть false.',
        'javax.validation.constraints.AssertTrue.message': 'Значение должно быть true.',
        'javax.validation.constraints.DecimalMax.message': 'Значение должно быть меньше или равно {0}.',
        'javax.validation.constraints.DecimalMin.message': 'Значение должно быть больше или равно  {0}.',
        'javax.validation.constraints.Digits.message': 'Числовое значение находится за пределами допустимого диапозона (&lt;{0} digits&gt;.&lt;{1} digits&gt;).',
        'javax.validation.constraints.Future.message': 'Должно быть в дальнейшем.',
        'javax.validation.constraints.Max.message': 'Значение должно быть меньше или равно{0}.',
        'javax.validation.constraints.Min.message': 'Значение должно быть больше или равно {0}.',
        'javax.validation.constraints.NotNull.message': 'Не должно быть null.',
        'javax.validation.constraints.Null.message': 'Должно быть null.',
        'javax.validation.constraints.Past.message': 'Должно быть в дальнейшем.',
        'javax.validation.constraints.Pattern.message': 'Должно соответствовать "{0}".',
        'javax.validation.constraints.Size.message': 'Размер значения должен быть между  {0} и{1}.'
    }
};
```

### Serbian

```js
PrimeFaces.locales ['sr'] = {
    closeText: 'Zatvori',
    prevText: 'Nazad',
    nextText: 'Napred',
    monthNames: ['Januar', 'Februar', 'Mart', 'April', 'Maj', 'Juni', 'Juli', 'Avgust', 'Septembar', 'Oktobar', 'Novembar', 'Decembar' ],
    monthNamesShort: ['Jan', 'Feb', 'Mar', 'Apr', 'Maj', 'Jun', 'Jul', 'Avg', 'Sep', 'Okt', 'Nov', 'Dec' ],
    dayNames: ['Nedelja', 'Ponedeljak', 'Utorak', 'Sreda', 'Četvrtak', 'Petak', 'Subota'],
    dayNamesShort: ['Ned', 'Pon', 'Uto', 'Sre', 'Čet', 'Pet', 'Sub'],
    dayNamesMin: ['N', 'P', 'U', 'S ', 'Č', 'P ', 'S'],
    weekHeader: 'Sedmica',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix:'',
    timeOnlyTitle: 'Samo Vreme',
    timeText: 'Vreme',
    hourText: 'Sat',
    minuteText: 'Minuta',
    secondText: 'Sekunda',
    currentText: 'Danas',
    ampm: false,
    month: 'Mesec',
    week: 'sedmica',
    day: 'Dan',
    allDayText: 'Celi Dan'
};
```

### Simplified Chinese

```js
PrimeFaces.locales['zh_CN'] = {
    closeText: '关闭',
    prevText: '上个月',
    nextText: '下个月',
    currentText: '今天',
    monthNames: ['一月','二月','三月','四月','五月','六月','七月','八月','九月','十月','十一月','十二月'],
    monthNamesShort: ['一月','二月','三月','四月','五月','六月','七月','八月','九月','十月','十一月','十二月'],
    dayNames: ['星期日','星期一','星期二','星期三','星期四','星期五','星期六'],
    dayNamesShort: ['日','一','二','三','四','五','六'],
    dayNamesMin: ['日','一','二','三','四','五','六'],
    weekHeader: '周',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: true,
    yearSuffix: '', // 年
    timeOnlyTitle: '仅时间',
    timeText: '时间',
    hourText: '时',
    minuteText: '分',
    secondText: '秒',
    ampm: false,
    month: '月',
    week: '周',
    day: '日',
    allDayText : '全天'
};
```

### Slovak

```js
PrimeFaces.locales ['sk'] = {
    closeText: 'Zavrieť',
    prevText: 'Predošlý',
    nextText: 'Nasledujúci',
    monthNames: ['Január', 'Február', 'Marec', 'Apríl', 'Máj', 'Jún', 'Júl', 'August', 'September', 'Október', 'November', 'December'],
    monthNamesShort: ['Jan', 'Feb', 'Mar', 'Apr', 'Máj', 'Jún', 'Júl', 'Aug', 'Sep', 'Okt', 'Nov', 'Dec'],
    dayNames: ['Nedeľa', 'Pondelok', 'Utorok', 'Streda', 'Štvrtok', 'Piatok', 'Sobota'],
    dayNamesShort: ['Ne', 'Po', 'Ut', 'St', 'Št', 'Pi', 'So'],
    dayNamesMin: ['Ne', 'Po', 'Ut', 'St', 'Št', 'Pi', 'So'],
    weekHeader: 'Týždeň',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Len čas',
    timeText: 'Čas',
    hourText: 'Hodina',
    minuteText: 'Minúta',
    secondText: 'Sekunda',
    currentText: 'Teraz',
    ampm: false,
    month: 'Mesiac',
    week: 'Týždeň',
    day: 'Deň',
    allDayText: 'Celý deň'
};
```

### Slovenian

```js
PrimeFaces.locales ['sl'] = {
    closeText: 'Zapri',
    prevText: 'Nazaj',
    nextText: 'Naprej',
    monthNames : ['Januar', 'Februar', 'Marec', 'April', 'Maj', 'Junij', 'Julij', 'Avgust', 'September', 'Oktober', 'November', 'December'],
    monthNamesShort : ['Jan', 'Feb', 'Mar', 'Apr', 'Maj', 'Jun', 'Jul', 'Avg', 'Sep', 'Okt', 'Nov', 'Dec'],
    dayNames : ['Nedelja', 'Ponedeljek', 'Torek', 'Sreda', '\u010Cetrtek', 'Petek', 'Sobota'],
    dayNamesShort : ['Ned', 'Pon', 'Tor', 'Sre', '\u010Cet', 'Pet', 'Sob'],
    dayNamesMin: ['N', 'P', 'T', 'S', '\u010C', 'P ', 'S'],
    weekHeader: 'Teden',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix:'',
    timeOnlyTitle: 'Samo \u010Das',
    timeText: '\u010Cas',
    hourText: '\u010Cas',
    minuteText: 'Minute',
    secondText: 'Sekunde',
    currentText: 'danes',
    ampm: false,
    month: 'mesec',
    week: 'teden',
    day: 'dan',
    allDayText: 'Cel dan'
};
```

### Spanish

```js
PrimeFaces.locales['es'] = {
    closeText: 'Cerrar',
    prevText: 'Anterior',
    nextText: 'Siguiente',
    monthNames: ['Enero','Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio', 'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'],
    monthNamesShort: ['Ene', 'Feb', 'Mar', 'Abr', 'May', 'Jun','Jul','Ago','Sep','Oct','Nov','Dic'],
    dayNames: ['Domingo','Lunes','Martes','Miércoles','Jueves','Viernes','Sábado'],
    dayNamesShort: ['Dom','Lun', 'Mar', 'Mie', 'Jue', 'Vie', 'Sab'],
    dayNamesMin: ['D','L','M','X','J','V','S'],
    weekHeader: 'Semana',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Sólo hora',
    timeText: 'Tiempo',
    hourText: 'Hora',
    minuteText: 'Minuto',
    secondText: 'Segundo',
    currentText: 'Fecha actual',
    ampm: false,
    month: 'Mes',
    week: 'Semana',
    day: 'Día',
    today: 'Hoy',
    clear: 'Claro',
    allDayText : 'Todo el día',
    messages: {  //optional for Client Side Validation
        'javax.faces.component.UIInput.REQUIRED': '{0}: Error de validación: se necesita un valor.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' debe ser un número formado por uno o varios dígitos.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\' debe ser un número entre -2147483648 y 2147483647. Ejemplo: {1}',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' debe ser un número formado por uno o varios dígitos.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' debe ser un número entre 4.9E-324 y 1.7976931348623157E308  Ejemplo: {1}',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' debe ser un número decimal positivo o negativo.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' debe ser un número decimal positivo o negativo formado por cero o más dígitos, que pueden incluir a continuación una coma decimal y una fracción.  Ejemplo: {1}',
	'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' debe ser un número formado por uno o varios dígitos.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' debe ser un número formado por uno o varios dígitos. Ejemplo: {1}',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' debe ser un número entre 0 y 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' debe ser un número entre 0 y 255.  Ejemplo: {1}',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' debe ser un carácter válido.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' debe ser un carácter ASCII válido.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' debe ser un número formado por uno o varios dígitos.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' debe ser un número entre -32768 y 32767 Ejemplo: {1}',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' debe ser \'true\' o \'false\'',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' debe ser \'true\' o \'false\'.  Cualquier valor diferente a \'true\' se evaluará como \'false\'.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Error de validación: el valor es mayor que el máximo permitido de \'{0}\'',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Error de validación: el valor es inferior que el mínimo permitido de \'{0}\'',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Error de validación: el atributo especificado no está entre los valores esperados {0} y {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Error de validación: el valor no tiene el tipo correcto.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Error de validación: el valor es mayor que el máximo permitido de \'{0}\'',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Error de validación: el valor es inferior que el mínimo permitido de \'{0}\'',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Error de validación: el atributo especificado no está entre los valores esperados {0} y {1}',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Error de validación: el valor no tiene el tipo correcto.',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' debe ser un número formado por uno o varios dígitos.',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' debe ser un número entre 1.4E-45 y 3.4028235E38  Ejemplo: {1}',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' no se ha podido reconocer como fecha.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\' no se ha podido reconocer como fecha. Ejemplo: {1}',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' no se ha podido reconocer como hora.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' no se ha podido reconocer como hora. Ejemplo: {1}',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' no se ha podido reconocer como fecha y hora.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' no se ha podido reconocer como fecha y hora. Ejemplo: {1}',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: debe especificarse el atributo \'pattern\' o \'type\' para convertir el valor \'{0}\'', 
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' no se ha podido reconocer como un valor de divisa.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' no se ha podido reconocer como un valor de divisa. Ejemplo: {1}',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' no se ha podido reconocer como porcentaje.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' no se ha podido reconocer como porcentaje. Ejemplo: {1}',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' no se ha podido reconocer como fecha.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' no es un número. Ejemplo: {1}',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' no es un patrón numérico.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' no es un patrón numérico. Ejemplo: {1}',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Error de validación: el largo es inferior que el mínimo permitido de \'{0}\'',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Error de validación: el largo es mayor que el máximo permitido de \'{0}\'',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Se debe establecer el patrón de Regex.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'El patrón Regex debe establecerse en un valor no vacío.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'El patrón Regex no coincide',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'El patrón Regex de \'{0}\' no coincide',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Error en expresión regular.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Error en expresión regular, \'{0}\'',
        //optional for bean validation integration in client side validation
        'javax.faces.validator.BeanValidator.MESSAGE': '{0}',
        'javax.validation.constraints.AssertFalse.message': 'debe ser falso',
        'javax.validation.constraints.AssertTrue.message': 'debe ser verdadero',
        'javax.validation.constraints.DecimalMax.message': 'debe ser menor que o igual a {0}',
        'javax.validation.constraints.DecimalMin.message': 'debe ser mayor que o igual a {0}',
        'javax.validation.constraints.Digits.message': 'valor numérico fuera de los límites (se esperaba (<{0} digitos>.<{1} digitos>)',
        'javax.validation.constraints.Future.message': 'debe ser una fecha futura',
        'javax.validation.constraints.Max.message': 'debe ser menor que o igual a {0}',
        'javax.validation.constraints.Min.message': 'debe ser mayor que o igual a {0}',
        'javax.validation.constraints.NotNull.message': 'no debe ser nulo',
        'javax.validation.constraints.Null.message': 'debe ser nulo',
        'javax.validation.constraints.Past.message': 'debe ser una fecha pasada',
        'javax.validation.constraints.Pattern.message': 'debe coincidir con "{0}"',
        'javax.validation.constraints.Size.message': 'el tamaño debe estar entre {0} y {1}'
    }
};
```

### Swedish

```js
PrimeFaces.locales['sv_SE'] = {
    closeText: 'Stäng',
    prevText: 'Föregående',
    nextText: 'Nästa',
    monthNames: ['januari', 'februari', 'mars', 'april', 'maj', 'juni', 'juli', 'augusti', 'september', 'oktober', 'november', 'december' ],
    monthNamesShort: ['jan', 'feb', 'mar', 'apr', 'maj', 'jun', 'jul', 'aug', 'sep', 'okt', 'nov', 'dec' ],
    dayNames: ['söndag', 'måndag', 'tisdag', 'onsdag', 'torsdag', 'fredag', 'lördag'],
    dayNamesShort: ['sön', 'mån', 'tis', 'ons', 'tor', 'fre', 'lör'],
    dayNamesMin: ['sö', 'må', 'ti', 'on', 'to', 'fr', 'lö'],
    weekHeader: 'Vecka',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Endast tid',
    timeText: 'Tid',
    hourText: 'timmar',
    minuteText: 'minuter',
    secondText: 'sekunder',
    currentText: 'Nuvarande datum',
    ampm: false,
    month: 'månad',
    week: 'vecka',
    day: 'dag',
    allDayText: 'Hela dagen',
    messages: {
        'javax.faces.component.UIInput.REQUIRED': '{0}: Valideringsfel: Värde är obligatoriskt.',
        'javax.faces.converter.IntegerConverter.INTEGER': '{2}: \'{0}\' måste vara ett numeriskt värde bestående av 1 eller flera siffror.',
        'javax.faces.converter.IntegerConverter.INTEGER_detail': '{2}: \'{0}\'måste vara ett numeriskt värde mellan -2147483648 och 2147483647 Example: {1}',
        'javax.faces.converter.DoubleConverter.DOUBLE': '{2}: \'{0}\' måste vara ett numeriskt värde bestående av 1 eller flera siffror.',
        'javax.faces.converter.DoubleConverter.DOUBLE_detail': '{2}: \'{0}\' måste vara ett numeriskt värde mellan 4.9E-324 and 1.7976931348623157E308  Example: {1}',
        'javax.faces.converter.BigDecimalConverter.DECIMAL': '{2}: \'{0}\' måste vara numeriskt.',
        'javax.faces.converter.BigDecimalConverter.DECIMAL_detail': '{2}: \'{0}\' måste vara numeriskt bestående av en eller flera siffror eller decimaler. Example: {1}',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER': '{2}: \'{0}\' måste vara ett numeriskt värde bestående av 1 eller flera siffror.',
        'javax.faces.converter.BigIntegerConverter.BIGINTEGER_detail': '{2}: \'{0}\' måste vara ett numeriskt värde bestående av 1 eller flera siffror. Example: {1}',
        'javax.faces.converter.ByteConverter.BYTE': '{2}: \'{0}\' måste vara ett numeriskt värde mellan 0 and 255.',
        'javax.faces.converter.ByteConverter.BYTE_detail': '{2}: \'{0}\' måste vara ett numeriskt värde mellan 0 and 255.  Example: {1}',
        'javax.faces.converter.CharacterConverter.CHARACTER': '{1}: \'{0}\' måste vara ett giltligt tecken.',
        'javax.faces.converter.CharacterConverter.CHARACTER_detail': '{1}: \'{0}\' måste vara ett giltligt ASCII tecken.',
        'javax.faces.converter.ShortConverter.SHORT': '{2}: \'{0}\' måste vara ett numeriskt värde bestående av 1 eller flera siffror.',
        'javax.faces.converter.ShortConverter.SHORT_detail': '{2}: \'{0}\' måste vara ett numeriskt värde mellan -32768 and 32767 Example: {1}',
        'javax.faces.converter.BooleanConverter.BOOLEAN': '{1}: \'{0}\' måste vara \'sant\' eller \'falskt\'',
        'javax.faces.converter.BooleanConverter.BOOLEAN_detail': '{1}: \'{0}\' måste vara \'sant\' eller \'falskt\'.  Any value other than \'true\' will evaluate to \'false\'.',
        'javax.faces.validator.LongRangeValidator.MAXIMUM': '{1}: Valideringsfel: Värdet är större än tillåtna värdet av\'{0}\'',
        'javax.faces.validator.LongRangeValidator.MINIMUM': '{1}: Valideringsfel: Värdet är mindre än tillåtna värdet av \'{0}\'',
        'javax.faces.validator.LongRangeValidator.NOT_IN_RANGE': '{2}: Valideringsfel: Det specifika attributet är inte mellan de förväntade värdena {0} och {1}.',
        'javax.faces.validator.LongRangeValidator.TYPE={0}': 'Valideringsfel: Värdet är av felaktig typ.',
        'javax.faces.validator.DoubleRangeValidator.MAXIMUM': '{1}: Valideringsfel: Värdet är större än det tillåtna värdet av \'{0}\'',
        'javax.faces.validator.DoubleRangeValidator.MINIMUM': '{1}: Valideringsfel: Värdet är mindre än tillåtna värdet av \'{0}\'',
        'javax.faces.validator.DoubleRangeValidator.NOT_IN_RANGE': '{2}: Valideringsfel: Det specifika attributet är inte mellan de förväntade värdena {0} och {1}',
        'javax.faces.validator.DoubleRangeValidator.TYPE={0}': 'Valideringsfel: Värdet är inte av korrekt typ',
        'javax.faces.converter.FloatConverter.FLOAT': '{2}: \'{0}\' måste vara ett numeriskt värde bestående av 1 eller flera siffror. ',
        'javax.faces.converter.FloatConverter.FLOAT_detail': '{2}: \'{0}\' måste vara ett numeriskt värde mellan 1.4E-45 och 3.4028235E38  Example: {1}',
        'javax.faces.converter.DateTimeConverter.DATE': '{2}: \'{0}\' felaktigt datumformat.',
        'javax.faces.converter.DateTimeConverter.DATE_detail': '{2}: \'{0}\' felaktigt datumformat. Example: {1}',
        'javax.faces.converter.DateTimeConverter.TIME': '{2}: \'{0}\' felaktigt tidsformat.',
        'javax.faces.converter.DateTimeConverter.TIME_detail': '{2}: \'{0}\' felaktigt tidsformat. Example: {1}',
        'javax.faces.converter.DateTimeConverter.DATETIME': '{2}: \'{0}\' felaktigt datum- och tidsformat.',
        'javax.faces.converter.DateTimeConverter.DATETIME_detail': '{2}: \'{0}\' felaktigt datum- och tidsformat. Example: {1}',
        'javax.faces.converter.DateTimeConverter.PATTERN_TYPE': '{1}: Ett \'format\' eller \'en typ\' av attribut must definieras för att konvertera värdet. \'{0}\'',
        'javax.faces.converter.NumberConverter.CURRENCY': '{2}: \'{0}\' är inte ett format för valuta.',
        'javax.faces.converter.NumberConverter.CURRENCY_detail': '{2}: \'{0}\' är inte ett format för valuta. Example: {1}',
        'javax.faces.converter.NumberConverter.PERCENT': '{2}: \'{0}\' är inte ett procentuellt värde.',
        'javax.faces.converter.NumberConverter.PERCENT_detail': '{2}: \'{0}\' är inte ett procentuellt värde. Example: {1}',
        'javax.faces.converter.NumberConverter.NUMBER': '{2}: \'{0}\' felaktigt datumformat.',
        'javax.faces.converter.NumberConverter.NUMBER_detail': '{2}: \'{0}\' är inte en siffra. Example: {1}',
        'javax.faces.converter.NumberConverter.PATTERN': '{2}: \'{0}\' är inte ett numeriskt format.',
        'javax.faces.converter.NumberConverter.PATTERN_detail': '{2}: \'{0}\' är inte ett numeriskt format. Example: {1}',
        'javax.faces.validator.LengthValidator.MINIMUM': '{1}: Valideringsfel: Längden är kortare än lägsta tillåtna värde \'{0}\'',
        'javax.faces.validator.LengthValidator.MAXIMUM': '{1}: Valideringsfel: Längden är längre än högsta tillåtna värde \'{0}\'',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET': 'Ett format måste definnieras.',
        'javax.faces.validator.RegexValidator.PATTERN_NOT_SET_detail': 'Ett format måste definieras för att kräva ett värde.',
        'javax.faces.validator.RegexValidator.NOT_MATCHED': 'Formatet är inte korrekt',
        'javax.faces.validator.RegexValidator.NOT_MATCHED_detail': 'Formatet för \'{0}\' är inte korrekt.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION': 'Fel i reguljära uttryck.',
        'javax.faces.validator.RegexValidator.MATCH_EXCEPTION_detail': 'Fel i reguljära uttryck, \'{0}\''
    }
};
```

### Traditional Chinese

```js
PrimeFaces.locales['zh_TW'] = {
    closeText: '關閉',
    prevText: '上個月',
    nextText: '下個月',
    currentText: '今天',
    monthNames: ['一月','二月','三月','四月','五月','六月','七月','八月','九月','十月','十一月','十二月'],
    monthNamesShort: ['一月','二月','三月','四月','五月','六月','七月','八月','九月','十月','十一月','十二月'],
    dayNames: ['星期日','星期一','星期二','星期三','星期四','星期五','星期六'],
    dayNamesShort: ['日','一','二','三','四','五','六'],
    dayNamesMin: ['日','一','二','三','四','五','六'],
    weekHeader: '周',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: true,
    yearSuffix: '', // 年
    timeOnlyTitle: '僅時間',
    timeText: '時間',
    hourText: '時',
    minuteText: '分',
    secondText: '秒',
    ampm: false,
    month: '月',
    week: '周',
    day: '日',
    allDayText : '全天'
};
```

### Turkish

```js
PrimeFaces.locales['tr'] = {
    closeText: 'kapat',
    prevText: 'geri',
    nextText: 'ileri',
    currentText: 'bugün',
    monthNames: ['Ocak','Şubat','Mart','Nisan','Mayıs','Haziran','Temmuz','Ağustos','Eylül','Ekim','Kasım','Aralık'],
    monthNamesShort: ['Oca','Şub','Mar','Nis','May','Haz', 'Tem','Ağu','Eyl','Eki','Kas','Ara'],
    dayNames: ['Pazar','Pazartesi','Salı','Çarşamba','Perşembe','Cuma','Cumartesi'],
    dayNamesShort: ['Pz','Pt','Sa','Ça','Pe','Cu','Ct'],
    dayNamesMin: ['Pz','Pt','Sa','Ça','Pe','Cu','Ct'],
    weekHeader: 'Hf',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Zaman Seçiniz',
    timeText: 'Zaman',
    hourText: 'Saat',
    minuteText: 'Dakika',
    secondText: 'Saniye',
    ampm: false,
    month: 'Ay',
    week: 'Hafta',
    day: 'Gün',
    allDayText : 'Tüm Gün'
};
```

### Vietnamese

```js
PrimeFaces.locales['vi'] = {
    closeText: 'Tắt',
    prevText: 'Tháng trước',
    nextText: 'Tháng sau',
    monthNames: ['Tháng 1', 'Tháng 2', 'Tháng 3', 'Tháng 4', 'Tháng 5', 'Tháng 6', 'Tháng 7', 'Tháng 8', 'Tháng 9', 'Tháng 10', 'Tháng 11', 'Tháng 12'],
    monthNamesShort: ['Tháng 1', 'Tháng 2', 'Tháng 3', 'Tháng 4', 'Tháng 5', 'Tháng 6', 'Tháng 7', 'Tháng 8', 'Tháng 9', 'Tháng 10', 'Tháng 11', 'Tháng 12' ],
    dayNames: ['Chúa Nhựt', 'Thứ Hai', 'Thứ Ba', 'Thứ Tư', 'Thứ Năm', 'Thứ Sáu', 'Thứ Bảy'],
    dayNamesShort: ['CN', 'Hai', 'Ba', 'Tư', 'Năm', 'Sáu', 'Bảy'],
    dayNamesMin: ['CN', 'T2', 'T3', 'T4', 'T5', 'T6', 'T7'],
    weekHeader: 'Tuần',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix:'',
    timeOnlyTitle: 'Chọn giờ',
    timeText: 'Giờ',
    hourText: 'Giờ',
    minuteText: 'Phút',
    secondText: 'Giây',
    currentText: 'Giờ hiện hành',
    ampm: false,
    month: 'Tháng',
    week: 'Tuần',
    day: 'Ngày',
    allDayText: 'Cả ngày'
};
```

### Georgian

```js
PrimeFaces.locales ['ge'] = {
    closeText: 'დახურვა',
    prevText: 'წინა',
    nextText: 'შემდეგი',
    monthNames: ['იანვარი', 'თებერვალი', 'მარტი', 'აპრილი', 'მაისი', 'ივნისი', 'ივლისი', 'აგვისტო', 'სექტემბერი', 'ოქტომბერი', 'ნოემბერი', 'დეკემბერი' ],
    monthNamesShort: ['იან', 'თებ', 'მარ', 'აპრ', 'მაი', 'ივნ', 'ივლ', 'აგვ', 'სექ', 'ოქტ', 'ნოვ', 'დეკ' ],
    dayNames: ['კვირა', 'ორშაბათი', 'სამშაბათი', 'ოთხშაბათი', 'ხუთშაბათი', 'პარასკევი', 'შაბათი'],
    dayNamesShort: ['კვ', 'ორშ', 'სამშ', 'ოთხშ', 'ხუთშ', 'პარ', 'შაბ'],
    dayNamesMin: ['კვი', 'ორშ', 'სამ', 'ოთხ', 'ხუთ', 'პარ', 'შაბ'],
    weekHeader: 'კვირა',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix:'',
    timeOnlyTitle: 'მხოლოდ დრო',
    timeText: 'დრო',
    hourText: 'საათი',
    minuteText: 'წუთი',
    secondText: 'წამი',
    currentText: 'დღევანდელი თარიღი',
    ampm: false,
    month: 'თვე',
    week: 'კვირა',
    day: 'დღე',
    allDayText: 'ყველა დღე',
    messages: {  //optional for Client Side Validation
        'javax.faces.component.UIInput.REQUIRED': '{0}: შეცდომა: ველის შევსება აუცილებელია.'
    }
};
```

### Ukrainian
```js
PrimeFaces.locales ['uk'] = {
    closeText: 'Закрити',
    prevText: 'Назад',
    nextText: 'Вперед',
    monthNames: ['Січень', 'Лютий', 'Березень', 'Квітень', 'Травень', 'Червень', 'Липень', 'Серпень', 'Вересень', 'Жовтень', 'Листопад', 'Грудень'],
    monthNamesShort: ['Січ', 'Лют', 'Бер', 'Квіт', 'Трав', 'Черв', 'Лип', 'Серп', 'Вер', 'Жовт', 'Лист', 'Груд'],
    dayNames: ['Неділя', 'Понеділок', 'Вівторок', 'Середа', 'Четвер', "П'ятниця", 'Субота'],
    dayNamesShort: ['Нед', 'Пон', 'Вівт', 'Сер', 'Чет', "П'ят", 'Суб'],
    dayNamesMin: ['Н', 'П', 'В', 'С ', 'Ч', 'П', 'Сб'],
    weekHeader: 'Неділя',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Тільки час',
    timeText: 'Час',
    hourText: 'Година',
    minuteText: 'Хвилина',
    secondText: 'Секунда',
    currentText: 'Сьогодні',
    ampm: false,
    month: 'Місяць',
    week: 'тиждень',
    day: 'День',
    allDayText: 'Весь день'
};
```

### Jalali-Persian
```js
PrimeFaces.locales ['fa'] = {
    closeText: 'بستن',
    prevText: 'قبل',
    nextText: 'بعد',
    currentText: 'امروز',
    monthNames: ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند'],
    monthNamesShort: ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند'],
    dayNames: ['یکشنبه', 'دوشنبه', 'سه شنبه', 'چهارشنبه', 'پنجشنبه', 'جمعه', 'شنبه'],
    dayNamesShort: ['یک', 'دو', 'سه', 'چهار', 'پنج', 'جمعه', 'شنبه'],
    dayNamesMin: ['ی', 'د', 'س', 'چ', 'پ', 'ج', 'ش'],
    weekHeader: 'ه',
    dateFormat: 'yy/mm/dd',
    firstDay: 6,
    isRTL: true,
    showMonthAfterYear: false,
    yearSuffix: ''
}
```

### Norwegian
```js
PrimeFaces.locales['nb_NO'] = {
    closeText: 'Lukk',
    prevText: 'Forrige', nextText: 'Neste',
    monthNames: ['januar', 'februar', 'mars', 'april', 'mai', 'juni', 'juli', 'august', 'september', 'oktober', 'november', 'desember' ],
    monthNamesShort: ['jan', 'feb', 'mar', 'apr', 'mai', 'jun', 'jul', 'aug', 'sep', 'okt', 'nov', 'des' ],
    dayNames: ['søndag', 'mandag', 'tirsdag', 'onsdag', 'torsdag', 'fredag', 'lørdag'],
    dayNamesShort: ['søn', 'man', 'tir', 'ons', 'tor', 'fre', 'lør'],
    dayNamesMin: ['sø', 'ma', 'ti', 'on', 'to', 'fr ', 'lø'],
    weekHeader: 'Uke',
    firstDay: 1,
    isRTL: false,
    showMonthAfterYear: false,
    yearSuffix: '',
    timeOnlyTitle: 'Kun tid',
    timeText: 'Tid',
    hourText: 'Time',
    minuteText: 'Minutt',
    secondText: 'Sekund',
    currentText: 'I dag',
    ampm: false,
    month: 'Måned',
    week: 'uke',
    day: 'Dag',
    allDayText: 'Hele dagen',
    messages: {
        'javax.faces.component.UIInput.REQUIRED': '{0}: Valideringsfeil: Verdi kreves.'
    }
};
```