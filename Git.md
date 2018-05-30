## Create repository server side

mkdir my_project.git

sudo chmod -R g+swX  my_project.git

cd my_project.git

git --bare init

## in case of permission problems execute

cd /path/to/my_project.git

sudo chgrp -R groupname .

sudo chmod -R g+rwX .

sudo find . -type d -exec chmod g+s '{}' +



## Clone repository client side

git clone user@server:/dir/project.git