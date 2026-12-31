# Burak Berber

**Data Scientist & Data Engineer** · Python, JavaScript and SQL

I build tools to check what a storefront records and measure what changes when a team tries a new design. My work spans event validation, data pipelines, experiment design and image classification.

[Interactive examples](https://burakberber.github.io/) · [EvoDOM demo](https://burakberber.github.io/evodom/) · [Experiment analysis and data pipelines](https://github.com/burakberber/evodom/tree/main/cloud)

## Can a favorite restaurant help you choose dinner abroad?

[**ChatAtlas**](https://burakberber.github.io/ChatAtlas/) compares a favorite from home with menus, review themes and dish prices in Berlin and London. Switch the reference restaurant to see how the ranking changes.

You can also extract shared places from [WhatsApp exports](https://burakberber.github.io/ChatAtlas/whatsapp-location-history.html), match Tripadvisor restaurant links and [convert Google Takeout to GPX, KML or GeoJSON](https://burakberber.github.io/ChatAtlas/google-maps-to-gpx.html). The browser processes your files locally. [Source and tests](https://github.com/burakberber/ChatAtlas)

## Did checkout send the right amount to Google Tag Manager?

A Turkish storefront displays **₺1.234,56**. The purchase event should carry the number `1234.56`. A string like `"1.234,56"` can look right in a preview and still fail validation.

[**GTM Purchase Validator**](https://github.com/burakberber/gtm-purchase-validator) checks the event in GTM Preview or from a local JSON file. With Node.js 22+, run this from the repository root:

```sh
node validate.mjs purchase.json
```

The [sample event](https://github.com/burakberber/gtm-purchase-validator/blob/main/purchase.json) returns `pass`. Change the value to the quoted string above and the validator reports `value must be a finite number`.

## Which storefront changes are worth an A/B test?

[**EvoDOM**](https://github.com/burakberber/evodom) lets you replay shopping sessions, import a click heatmap, and compare possible changes to a storefront.

In the [interactive planner](https://burakberber.github.io/evodom/#library), five effort points cover **23 of 26** example priority points. Picking the best immediate gain per point covers 22. Lower the budget to two and see which idea takes priority. The score measures coverage of shopper needs. Sales impact still requires a controlled experiment.

## How do raw events become experiment results?

The [EvoDOM data pipeline](https://github.com/burakberber/evodom/blob/main/cloud/README.md) exports daily SQLite records to Parquet. An Athena SQL example explores the partitions. A separate Python report compares randomized groups using the original assignment list, including people who generated no events.

## More reproducible examples

| Question | Project |
| --- | --- |
| Does a promotion calendar improve daily demand forecasts? | [ARIMA vs ARIMAX · Python](https://burakberber.github.io/forecast-error.html) |
| Why can per-digit accuracy and a confusion matrix disagree in the same image classification demo? | [MNIST with TensorFlow.js](https://github.com/burakberber/cnn-tensorflow-js#evaluation) |
| Does a search for `ığdır` find `IĞDIR`? | [Turkish locale tests · Node.js](https://github.com/burakberber/turkce-veri-testleri) |
