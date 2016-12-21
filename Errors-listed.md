## Cannot read property 'FacebookAuthProvider' of undefined ...  
**Solution:** see this [issue](https://github.com/angular/angularfire2/issues/576). They explain that you need add a line (340) with this code `firebase = firebase.firebase;` in the file **bundles/angularfire2.umd.js**.

## Cannot find namespace firebase
**Solutin:** see this [issue](https://github.com/angular/angularfire2/issues/529) .Upgrade your version of angularfire2 (beta 6 ok).
