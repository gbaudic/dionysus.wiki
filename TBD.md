# To Be Done

Here are some of the known areas which in my opinion clearly need some improvement, or some new cool features that would make the software better. 
Please note that lists are not ordered in any way.

## Known bugs or missing features

These two ones are likely to have caused the reject of the software for real use.

* <s>If you do not know the password, clicking 'Cancel' on the password dialog will give you access to the software (instead of closing it).</s> _Corrected in version 0.1.5_
* The software features JTable's listing users, transactions and articles. Although the databases behind them are updated at each modification, the tables get refreshed only by closing and opening the software again. For real use, it quickly becomes annoying.

Minor ones are:

* In the 'Cash desk' view, the size of several components is not fixed, thus making the GUI appear differently depending on the name of the current user or the name of the articles in inventory.
* In the 'Cash desk' view, some labels are not cleaned properly at some stages.
* <s>Search boxes do not work.</s> _Corrected in version 0.1.5_
* Error-checking is missing in several parts. For example, it is highly likely that you can register new articles with a negative price. After all, paying customers to get your products can be a good business plan...
* Working with non-integer quantities (which often arises when dealing with weights or volumes) is not implemented. This would trigger a locale problem, as different countries may be using different separators (',' in France vs '.' in other countries).
* For the first ticket, you have to select the 'default' user manually.

plus some others I may have missed and you may notice if you play with the software a little bit. Please open a pull request or an issue if you find one! 

## Areas of improvement

They are numerous; recall that the software is advertised as 'alpha' quality.

* Put the password in a hidden file (like in the 'original software').
* Make the software database files plain text (I used binary files because I found the API much easier to learn).
* The software only outputs tickets as text files in a subdirectory called 'tickets', the name used is the Unix timestamp. It may be useful to pick something more relevant (increasing ticket number...) and/or to support specific printing material.
* If you do not follow the workflow for a ticket (choose user; pick article/price/quantity; select payment method), behaviour of the software is undefined: it does not crash, but you no longer know what it exactly expects.
* There is absolutely no support for credit card or student payment card systems, although these payment methods are listed.
* The software does not implement VAT (Value Added Tax) or any local equivalent.
* The software only knows Euro as a currency, the € symbol is hard-coded. It would be useful to implement a Settings page to tweak such parameters, and, more generally, to prepare the software for full i18n.
* KILLER FEATURE: introduce a feature to read barcodes, eg. by embedding ZXing library (or similar) to be able to read barcodes with a webcam or more modestly, with a specific reading equipment. Since our student pub had nothing like this, I had no reason to code such stuff. Beware: since the system is highly likely to have to operate in poor lighting conditions, it may not be such a good idea.
* Correct the focus in 'Cash desk' view so you less need the mouse when typing product codes.
* Add some keyboard shortcuts. Especially, bind the digits on the keyboard to the corresponding buttons in the 'Cash desk' view. Adding a button to validate entries in this area may be useful too, although keyboard designers created a key called 'Enter' for this very purpose ;-) But for touchscreen-based systems, it can be helpful.
* The account system would have to be entirely rewritten if you plan to use it in another way, especially for a store loyalty program. Not very meaningful for a student pub, but likely of interest for a regular shop. 
* In the 'Cash desk' view, there is a text area where you can see what is on the ticket so far. As far as I remember, there is no possibility to remove articles or decrease quantities (increasing is however possible) without restarting... It may be nice to display each article as a clickable entry you can modify or delete with a few clicks - this may require an UI component change.
* Add support for temporary special offers (3 for the price of 2, 50% off...).
* Add support for multiple vendors in the shop (specific login/password instead of only 1 password for all).
* Redesign the 'Cash desk' view: reduce the bottom pane which contains alerts, make more room for the ticket...
* Add support for a 'suppliers' pane.
* Add article categories to make a better use of the screen real estate in the 'Cash view'. These could use images instead of text. Add a 'Categories' pane to manage this.
