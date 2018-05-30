## Create repository server side

mkdir my_project.git
sudo chmod -R g+swX  my_project.git
cd my_project.git

git --bare init


## Clone repository client side

git clone user@server:/dir/project.git