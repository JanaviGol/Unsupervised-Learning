# Summary Report – Mall Shopper Profiling

## 1. Business Problem & Dataset
Ek bade Indian mall ka manager jaanna chahta hai ki alag-alag shoppers kaise kharch karte hain, taaki store layout, promotions aur loyalty rewards sahi logon ko diye ja sake. Humne Kaggle ka Mall Customer Segmentation dataset use kiya, jisme 200 customers ke Gender, Age, Annual Income (k$) aur Spending Score (1-100) hain. Data clean hai aur missing values nahi hain.

## 2. Features: 2D vs 5D
Do experiments kiye. 2D me sirf AnnualIncome aur SpendingScore liye, aur 5D me Age, AnnualIncome, SpendingScore aur Gender_enc liye. Scaling StandardScaler se ki kyunki teeno algorithms distance par kaam karte hain. K-Means ka silhouette 2D me zyada aaya (~0.55 vs ~0.3), kyunki Age aur Gender se clusters mix ho gaye. Isliye 2D ko final rakha.

## 3. Best Algorithm
K-Means (k=5), Hierarchical (ward) aur DBSCAN compare kiye Silhouette, Davies-Bouldin aur Calinski-Harabasz se. K-Means aur Hierarchical ne almost same, best result diya aur dono me ~80-90% customers same cluster me aaye. DBSCAN ne kuch shoppers ko noise bana diya, kyunki wo clusters ke boundary par the. Business intuition se bhi 5 clusters sahi lagte hain, jo scatter plot me pehle se dikh rahe the. K-Means ka stability check bhi pass hua.

## 4. Shopper Segments
- **Big Spenders:** High income aur high spending wale premium customers.
- **Careful Spenders:** High income par kam kharch karne wale.
- **Young Aspirers:** Kam income par zyada kharch karne wale young log.
- **Budget Shoppers:** Kam income aur kam spending, discount dhundhne wale.
- **Average Shoppers:** Beech wala bada regular group.

## 5. Next Steps
Pehle to purchase category, visit frequency aur loyalty app ka behavioural data jodna chahiye, taaki segments aur strong bane. Phir semi-supervised methods try kar sakte hain jab kuch customers ke labels mil jaye. Aakhir me ek real-time persona tagging API mall app me lagayi ja sakti hai, jo naye customer ko turant persona bata ke personalised offer bheje.