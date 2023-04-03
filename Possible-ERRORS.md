# 🟥 Importing **Error**

### ERROR: 
![image](https://user-images.githubusercontent.com/55808030/229607523-015978d0-5e02-40e5-8e5b-b3ad75cf99d8.png)
It might be an error occuring while Importing File which is caused of some mistakes in seporator on Windows. 

### FIXES: 
In case of this error while this command is completed `npm run strapi import -- -f gums.tar.gz.enc --key gums` it is necessarily to open this destination `backend/node_modules/@strapi/data-transfer/lib/file/providers/source/index.js` and on 144 line edit to such code.
![image](https://user-images.githubusercontent.com/55808030/229607819-557e2598-d154-498d-ae47-d4506c4164e1.png)
