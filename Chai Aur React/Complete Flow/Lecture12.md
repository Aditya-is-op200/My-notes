A tag use karnA CHAHIYE KYA ? {INTERVIEW QN}
Link is used inplace of a tag 
a tag jab bhi use karte hai to pura page reload hota hai , aur react ke andar refresh wala concept hi nhi hai seedhe dom compare hota aur new values inject hojati . isiliye link tag

href ki jagah to="/" likhte hai isme 

nAVlINK 
![[Pasted image 20260701021753.png]]
automatically ye navlink aapko batadega ki aap jis page pehaiwo active pg hai kya , eg ki matlb kya aap /about p eho kya , matlab url ke andar about hai to matlab aap active ho us page ke andar 

![[Pasted image 20260701022012.png]]


---

Hum pehle ye karre the ![[Pasted image 20260701135922.png]]
But kyu reactdomrouter har jagah use kiya hai humne to aise nhi karsakte, hum seedhe index.html me jaaatein hai aur kaam karte hai , sir kop realize hua ki app.jsx ka use hi nhi hai is code me 

![[Pasted image 20260701140114.png]]hum app hatake ROuteProvdier jo ek self closing component hai . 
Ye RouterProvider ek prop leta hai ,  jab tak ye ek prop nhi lega tab tak ye kaam nhi karta 
![[Pasted image 20260701140718.png]]

To app ki jagah routerprovider likhe aur ek router likha uske andar = {router } karke , but router likha hi nhi hai abhi . 

Ye router banane ke liye createBrowserMethod ko import karana padta hai , kha se aya ? ye hota hai reactRouter ke andar . Ye hai kya ? ye ek method hai jiske andar array hai . Ye 2 tarike se banata hai , pehle pehla tareeka -> 
Jo array hai uske andar saare objects daaldo .
foR EG -> 
1ST object jiske andar path hoga 
path : '/'

.
Accha hum chahte ki header and foooter same rhe , uske andar ke componenets bas change hote rhe . For eg home page ka change ho fir contanct us change ho but headerfotter same rhe , wk tarika karne ka hai ye ki teeno ko baar baar render karao but wo efficient nhi hai , to ek aur tareeka hai ki ek Layout karke jsx bano src me usko in general routes bhi name karte hai ,


Ab hum chahte hai ki dynamically hum cheeze paas karde , to wo kaise karsatke , Uske liye react-dom se milta hai {Outlet} usko import kara lo pehle to and wo karta kya hai ki->
Wo layout ko as a base use karlega aur usme jo bhi cheezein aaengi uparka aur neecheka usey same rkhega 
Jha pe bhi aapne outlet dediya vha pe cheezein change karsakte ho 

```
       <Header></Header>

       <Outlet></Outlet>

       <Footer></Footer>
```
TO YHA PE upar neeche ka same rhega bas outlet me cheezein change hogi 


Accha hume index file me batana padega ki ek Layout dera hu mai aur uske andar hora hai sab kuch 
Home ke andar aboutus hai , home ke andar contact us . So baically iske andar ensting hori hai 


path : '/' top level element hai ,uske andar nesting hori . to iske andar kya zheeze denge wo isey batana padta hai . to iske andar element hoga joki layout hai . element : <Layout/>
Ab kyuki further iske andar aur objects hai to hume children banana pada 



![[Pasted image 20260701181521.png]]

![[Pasted image 20260701181534.png]] 
jab humne link aad kardi but 
kyuki main router wali file me iski link nhi daali isiliye nhi hoga ye abhi work
. to usko add karo jaake vha ![[Pasted image 20260701181959.png]] 
ISME .

YE LENGTHY WAY HAI TO ISKA EASIER WAY AB ->
![[Pasted image 20260701182152.png]]

THIS WAS THE OTEHR WAY 


---
Ab hum seekh rhe 
```
<Route path='user/:userid' element={<User />} />
```

ki jaise different log fr eg fb user karte to baki sab same rehta bas id change hoti jis wajah se thoda bohot data change hota, to ab vhi seekh rhe 

ye basically tareeka hai how to take dynamic data ka 



---

Ab hum loader padhenge , jaise koi api calling karte hai to data fecth karna hota hai , to usko fast banane ke liye jaise hi hove kare github pe to kuch load hoajyae , to us liye loader . 
Aap chahe to loader ke andar hi api calling kar sakte .
Ye cheeze 