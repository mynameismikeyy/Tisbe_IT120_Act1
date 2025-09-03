# Git Commands for IT120 Activity 1

git init
git add .
git commit -m "Initial commit with main contents"

git checkout -b Tisbe_B1
git add Profile.txt
git commit -m "Added extra details in Profile.txt"

git checkout master
git checkout -b Tisbe_B2
git add Education.txt
git commit -m "Added extra details in Education.txt"

git checkout master
git checkout -b Tisbe_B3
git rm Test.py
git add Background.txt
git commit -m "Updated Background.txt and removed Test.py"

git checkout master
git checkout -b Tisbe_B4
git rm Test.py
git add Readme.txt
git commit -m "Updated Readme.txt and removed Test.py"

git remote add origin https://github.com/mynameismikeyy/Tisbe_IT120_Act1.git
git push -u origin master
git push -u origin Tisbe_B1
git push -u origin Tisbe_B2
git push -u origin Tisbe_B3
git push -u origin Tisbe_B4
