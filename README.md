# Rose Food Website

## Netlify par live karne ka tareeqa (computer se)
1. github.com par account bna kar "New repository" banayein (naam: rose-food, Private).
2. "uploading an existing file" par click karein. ZIP extract karke `rose-food` folder ke ANDAR ki tamam files aur folders (public, netlify, netlify.toml, package.json) drag karein, phir "Commit changes".
3. app.netlify.com > Add new project > Import an existing project > GitHub > rose-food > Deploy.
4. Project configuration > Environment variables > Add:
   - Key: ADMIN_PASSWORD
   - Value: mazboot password (kam az kam 8 characters)
5. Deploys > Trigger deploy > Deploy project.

Note: Netlify ka drag-and-drop deploy use na karein; us se admin panel aur orders kaam nahi karenge.

## Admin panel
Address: https://AAP-KI-SITE.netlify.app/manage-rf/
Website par is ka koi link nahi. Is address ko bookmark kar lein.

## Pehle din
- Products: har item ki qeemat aur asli photo lagayein (qeemat 0 ho to "Price on WhatsApp" likha aata hai).
- Settings: delivery fee, city/address, payment details (JazzCash/Easypaisa waghera).
- Aik test order kar ke admin mein check karein, phir delete kar dein.

## Password bhool jayein
Netlify mein ADMIN_PASSWORD badal kar dobara deploy karein.
