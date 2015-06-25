Чтобы использовать сервисы как компоненты Yii2, необходимо добавить в секцию components следующий конфиг:
```
'stockService' => [
  'class' => 'ITMH\ServiceTools\Extensions\Yii\ServiceToolsComponent',
  'service' => 'ITMH\ServiceTools\Services\SoapService',
  'options' => [
    'url' => 'http://www.webservicex.net/StockQuote.asmx?WSDL',
    'soapOptions' => [
      'login' => 'foo',
      'password' => 'bar'
    ]
  ]
]
```