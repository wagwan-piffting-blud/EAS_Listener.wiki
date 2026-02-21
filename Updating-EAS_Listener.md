# Updating

Wondering how to update your version of EAS_Listener to the latest version? Did you get a pop-up from the dashboard there is a new version available? There are two unique ways to update EAS_Listener, depending on _when_ you downloaded it initially, so make sure you select the solution that fits when you first downloaded the code (or that matches your current version, more on that in the bolded note below). If you're a new user, you're likely going to use the Image Code method.

## Build Code - From Repo Direct (most downloads before v0.3.0)

From the folder that you saved the code to, open a terminal in that folder and run:

```bash
docker-compose down
git pull
docker-compose up -d --build
```

---

## Image Code - Newer Builds (most downloads after v0.3.0)

From the folder that has docker-compose.yml for EAS_Listener, open a terminal in that folder and run:

```bash
docker-compose pull
docker-compose down
docker-compose up -d
```

**IMPORTANT NOTE: After version v0.3.0, the default docker-compose.yml file was changed to the Image Code method, meaning most users will now be able to pull images directly from the GitHub Container Registry, which streamlines updates. If you have not updated docker-compose.yml yourself, and you're running a version of EAS_Listener greater than v0.3.0, then you will most likely be using the Image Code update method in the future after applying that version.**

---

Yes, it's really that simple to update! If you run into any problems when updating, file an [issue](https://github.com/wagwan-piffting-blud/EAS_Listener/issues) with the correct template and I will help you. Thanks!