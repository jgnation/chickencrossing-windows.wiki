Android In-app Purchases
========================
- To test no network connectivity, use airplane mode.
- Successful in-app purchase.  To test, ensure ads are displayed, then make the purchase. The ads should disappear, and the Store should say that I already own premium.
- Restoration.  After testing the successful in-app purchase, uninstall and reinstall the app.  Attempt to restore.  It should be successful, the ads should disappear and the Store should say I already own premium.
- Test accessing the store with no connection (use airplane mode).  The screen should say "please check network connection." (Note: On Galaxy S2 the screen will just say 'Requesting store data...' indefinitely).
- Access the store with the network available so that the Buy/Restore screen is shown.  Now disable the network connection (use airplane mode).  Attempt to make a purchase and attempt to restore.
- While running the above test, with the network connection still disabled, press the retry button. The phone should attempt to request store data and then say "check network".  Now, enable the network connection and press retry again.
- With the retry button showing, hit back to go back to the main screen _and then_ turn the network back on.  Go to the store.  You should be greeted with the buy/restore screen.
- Test attempting to make a purchase with an account that has already purchased the item.  Google Play or iTunes should notify the user that the item can be downloaded for free again.
- Test starting to make a purchase and then cancelling in the middle of the process.