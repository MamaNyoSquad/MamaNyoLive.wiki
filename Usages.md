# Before you Begin

Make sure OBS or your preferred software is configured to use browser sources and its DevTools on `localhost`. For more information, you may refer to our [Getting Started documentation](https://github.com/MamaNyoSquad/MamaNyoLive/wiki/Getting-Started).

# Lower Thirds

Source code: [`lowerThirds.html`](https://github.com/MamaNyoSquad/MamaNyoLive/blob/deploy/lowerThirds.html)

Lower Thirds provide brief information about the stream, as well as news-like contents that briefly describe the stream's event.

The design language is based from BBC News' version of their lower thirds, with some modifications to the fonts and palette.

This overlay has a number of JavaScript functions that are as follows:

## `openLower()`

This function opens the Lower Third, with the default lower ticker values and clock being displayed by default. The Headline and Commentator tickers are initially hidden, which can be activated using their corresponding functions.

## `` editLower([`..`, `..`, ..]) ``

This function modifies the lower ticker values to be the user-inputted ones. In addition, they will be shown in an infinite cycle, which is dependent on the number of values in each ticker.

**IMPORTANT:** Each value must be encapsulated in backticks (eg. `` `[your text here]` ``) as they will be rendered using [`innerHTML`](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML), which will be useful for date and time.

## `openHdl("headline", "description")`

This function opens the Headline ticker, supplying the headline and description before it appears into view. Re-executing this function with the new values will lower the ticker before modifying the values and reappearing again.

**IMPORTANT:** While `headline` and `description` can be rendered using single or double-quotes (as they are rendered using [`innerText`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/innerText)), failure to invoke these values will result in the ticker showing as "Undefined".

## `closeHdl()`

This function closes the Headline ticker. If the Commentator ticker is also opened, it will close that ticker as well.

## `openCmntr("commentator")`

This function opens the Commentator ticker, supplying information such as the headline subtitle or the presenter name. Re-executing this function with the new values will lower the ticker before modifying the values and reappearing again.

**IMPORTANT:** Just like the Headline ticker (along with the same treatment of invoking the values upon execution), failure to invoke the value will result in the ticker showing as "Undefined".

## `closeCmntr()`

This function closes the Commentator ticker.

## `closeTick()`

This function closes all tickers.