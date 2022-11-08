[Following steps are for quick use and not extensively explained]

1. One-time Setup: Open `Moonshine > Settings > Vagrant> Linked Instances` and Add an entry for [DominoVagrant/demo](https://github.com/DominoVagrant/demo) : http://127.0.0.1:8096
2. Open the CameraAPI project
3. If you make any changes in CameraAPI, you'll need to rerun the steps here
4. Select CameraAPI and run `Project > Build on Vagrant`
5. Select CameraAPI and run `Project > Deploy Database`
6. Select CameraAPI and run `Project > Generate Java Agents`
7. Select CameraAPI_JavaAgents and run `Project > Run on Vagrant`
8. Select CameraAPI and run `Project > Generate Apache Royale project`
9. Select CameraAPIRoyaleApplication and run `Project > Build Project`
10. Select CameraAPIRoyaleApplication and run `Project > Deploy to Vagrant Server`. If you forget the application URL and want to reopen it, you can rerun this step only 
11. The interface will open automatically in your default browser