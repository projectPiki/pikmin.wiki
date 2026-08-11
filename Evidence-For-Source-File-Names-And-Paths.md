While the MetroWerks linker map gives a mostly definitive listing of the names for translation units from the original source code, the Win32 version of Pikmin 1 contains several exclusive translation units which we strive to also name accurately.  We also wish to mirror the original directory structure as closely as possible as it gives a clearer image of how everything fits together.  To that end, we can turn to object file names found in the ILK files and `__FILE__` macro expansions found in the `_Error` functions in the DLL files for clues.

To my knowledge, the order in which the object files are presented in the below tables represents the linking order of each executable (not including information regarding static libraries).

# IMPORTANT NOTE UNTIL THIS PAGE IS PROPERLY UPDATED (TODO)

The "sysDolphin" directory is confirmed to have existed from a source(?) in New Play Control! Pikmin (rather than it being just the name of a library).  Additionally, the files contained in that directory have many differences in the Win32 version of Pikmin.  This must mean that the developers had two copies of some files: one in "sysCore" for Windows, and another in "sysDolphin" for GCN.  Also, there was a sysBootupDolphin folder for sysBootup.cpp.

So here is the TODO: Figure out what the source for this information is (Troy posting a txt file on Discord is not enough) and add that to this page in an appropriate manner.

## Additional information

For reasons that are unknown, certain `__FILE__` macro expansions contain the original capitalization of the filepaths.  This includes the following:
- C:\\Development\\DolphinPiki\\sysCore\\sysNew.cpp
- C:\\Development\\DolphinPiki\\plugPiki\\_userYamashita\\P2DPane.cpp
- C:\\Development\\DolphinPiki\\sysCommon\\age.cpp
- C:\\Development\\DolphinPiki\\filterDVW\\dvwMaterial.cpp

In sysCore.dll, a runtime assert from code found in the header "c:\\development\\dolphinpiki\\syscommon\\llist.h" gives us a rare piece of evidence proving that the original development repository mingled source and header files with one-another.  We have not done that in our decompilation repository and have no plans to switch to such an arrangement.

## sysBootup.exe

Program database file:
- C:\\Development\\DolphinPiki\\sysBootup\\Debug\\sysBootup.pdb

Resource file:
- .\\Debug\\sysBootup.res

|ILK Object File Path|MSVC `__FILE__` Macro Expansion|
|-|-|
|.\\Debug\\sysBootup.obj||

## sysCore.dll

Program database file:
- C:\\Development\\DolphinPiki\\sysCore\\Debug\\sysCore.pdb

Import library file:
- C:\\Development\\DolphinPiki\\sysCore\\Debug\\sysCore.lib

Resource file:
- .\\Debug\\sysCore.res

|ILK Object File Path|MSVC `__FILE__` Macro Expansion|
|-|-|
|.\\Debug\\graphics.obj|c:\\development\\dolphinpiki\\syscommon\\graphics.cpp|
|.\\Debug\\grLight.obj||
|.\\Debug\\shapeBase.obj|c:\\development\\dolphinpiki\\syscommon\\shapebase.cpp|
|.\\Debug\\shpLightFlares.obj||
|.\\Debug\\shpObjColl.obj||
|.\\Debug\\shpRoutes.obj||
|.\\Debug\\node.obj||
|.\\Debug\\matMath.obj||
|.\\Debug\\sysMath.obj||
|.\\Debug\\ayuStack.obj|c:\\development\\dolphinpiki\\syscommon\\ayustack.cpp|
|.\\Debug\\age.obj|C:\\Development\\DolphinPiki\\sysCommon\\age.cpp|
|.\\Debug\\atx.obj||
|.\\Debug\\baseApp.obj||
|.\\Debug\\camera.obj||
|.\\Debug\\cmdStream.obj||
|.\\Debug\\controller.obj||
|.\\Debug\\id32.obj||
|.\\Debug\\stdSystem.obj|c:\\development\\dolphinpiki\\syscommon\\stdsystem.cpp|
|.\\Debug\\stream.obj||
|.\\Debug\\streamBufferedInput.obj||
|.\\Debug\\string.obj||
|.\\Debug\\timers.obj||
|.\\Debug\\triStripifier.obj||
|.\\Debug\\oglGraphics.obj||
|.\\Debug\\oglShapeOpt.obj||
|.\\Debug\\texture.obj|c:\\development\\dolphinpiki\\syscore\\texture.cpp|
|.\\Debug\\alignedstream.obj||
|.\\Debug\\attachModule.obj||
|.\\Debug\\atxbuffer.obj|c:\\development\\dolphinpiki\\syscore\\atxbuffer.cpp|
|.\\Debug\\atxDirectRouter.obj||
|.\\Debug\\controllerMgr.obj||
|.\\Debug\\fileIO.obj||
|.\\Debug\\gameApp.obj||
|.\\Debug\\moduleMgr.obj||
|.\\Debug\\sysNew.obj|c:\\development\\dolphinpiki\\syscore\\sysnew.cpp|
|.\\Debug\\system.obj|c:\\development\\dolphinpiki\\syscore\\system.cpp|
|.\\Debug\\tcpStream.obj||
|.\\Debug\\uiCore.obj||
|.\\Debug\\uiRenderWindow.obj||
|.\\Debug\\uiTools.obj||
|.\\Debug\\uiWindow.obj||
|.\\Debug\\wSocket.obj|c:\\development\\dolphinpiki\\syscore\\wsocket.cpp|

## plugPiki.dll

Program database file:
- C:\\Development\\DolphinPiki\\plugPiki\\Debug\\plugPiki.pdb

Import library file:
- C:\\Development\\DolphinPiki\\plugPiki\\Debug\\plugPiki.lib

Static library files:
- .\\_userColin\\Debug\\_userColin.lib
- .\\_userNakata\\Debug\\_userNakata.lib
- .\\_userKando\\Debug\\_userKando.lib
- .\\_userNishimura\\Debug\\_userNishimura.lib
- .\\_userYamashita\\Debug\\_userYamashita.lib
- .\\_userOgawa\\Debug\\_userOgawa.lib

Filepaths from anonymous namespace symbols:
- c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawgameinfo.cpp
- c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawworldmap.cpp
- c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\effectmgr2d.cpp

|ILK Object File Path|MSVC `__FILE__` Macro Expansion|
|-|-|
|.\\Debug\\attachModule.obj||
|.\\Debug\\sysNew.obj|C:\\Development\\DolphinPiki\\sysCore\\sysNew.cpp|
|.\\Debug\\attachPlugPiki.obj||
|.\\Debug\\plugPiki.obj||
|.\\Debug\\gameflow.obj||
|.\\Debug\\gui.obj||
|.\\Debug\\parameters.obj||
|.\\Debug\\moviePlayer.obj|c:\\development\\dolphinpiki\\plugpiki\\_usercolin\\movieplayer.cpp|
|.\\Debug\\memoryCard.obj||
|.\\Debug\\ninLogo.obj||
|.\\Debug\\titles.obj||
|.\\Debug\\movSample.obj||
|.\\Debug\\game.obj||
|.\\Debug\\gamePrefs.obj||
|.\\Debug\\cinePlayer.obj||
|.\\Debug\\dayMgr.obj||
|.\\Debug\\lightPool.obj||
|.\\Debug\\gameExit.obj||
|.\\Debug\\newPikiGame.obj|c:\\development\\dolphinpiki\\plugpiki\\_usercolin\\newpikigame.cpp|
|.\\Debug\\introGame.obj||
|.\\Debug\\mapSelect.obj||
|.\\Debug\\cardSelect.obj||
|.\\Debug\\gameSetup.obj||
|.\\Debug\\animMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_usercolin\\animmgr.cpp|
|.\\Debug\\mapMgr.obj||
|.\\Debug\\gauges.obj||
|.\\Debug\\dynsimulator.obj||
|.\\Debug\\panitestsection.obj||
|.\\Debug\\panianimator.obj|c:\\development\\dolphinpiki\\plugpiki\\_usernakata\\panianimator.cpp|
|.\\Debug\\pcamcameramanager.obj||
|.\\Debug\\tekimgr.obj||
|.\\Debug\\nakatacode.obj||
|.\\Debug\\pcamcamera.obj||
|.\\Debug\\panipikianimmgr.obj||
|.\\Debug\\panitekianimator.obj||
|.\\Debug\\nlibmath.obj||
|.\\Debug\\nlibsystem.obj||
|.\\Debug\\pcammotionevents.obj||
|.\\Debug\\nlibgeometry.obj||
|.\\Debug\\nlibstring.obj||
|.\\Debug\\tekinakata.obj||
|.\\Debug\\tekistrategy.obj||
|.\\Debug\\tekianimationmanager.obj||
|.\\Debug\\tekibteki.obj|c:\\development\\dolphinpiki\\plugpiki\\_usernakata\\tekibteki.cpp|
|.\\Debug\\teki.obj||
|.\\Debug\\pcamcameraparameters.obj||
|.\\Debug\\nlibgraphics.obj||
|.\\Debug\\nlibgeometry3d.obj||
|.\\Debug\\peve.obj||
|.\\Debug\\pevemotionevents.obj||
|.\\Debug\\peveconditions.obj||
|.\\Debug\\nlibfunction.obj||
|.\\Debug\\taichappy.obj||
|.\\Debug\\taiotimoti.obj||
|.\\Debug\\taiswallow.obj||
|.\\Debug\\taishell.obj||
|.\\Debug\\taicollec.obj||
|.\\Debug\\tainapkid.obj||
|.\\Debug\\taikinoko.obj||
|.\\Debug\\taipalm.obj||
|.\\Debug\\taimizinko.obj||
|.\\Debug\\taiiwagen.obj|c:\\development\\dolphinpiki\\plugpiki\\_usernakata\\taiiwagen.cpp|
|.\\Debug\\tekipersonality.obj|c:\\development\\dolphinpiki\\plugpiki\\_usernakata\\tekipersonality.cpp|
|.\\Debug\\tekiconditions.obj||
|.\\Debug\\tekiinteraction.obj||
|.\\Debug\\tekievent.obj||
|.\\Debug\\paraparameters.obj||
|.\\Debug\\nlibspline.obj||
|.\\Debug\\tekiparameters.obj||
|.\\Debug\\tai.obj||
|.\\Debug\\taireactionactions.obj||
|.\\Debug\\taieffectactions.obj||
|.\\Debug\\taimotionactions.obj||
|.\\Debug\\taiattackactions.obj||
|.\\Debug\\taibasicactions.obj||
|.\\Debug\\taijudgementactions.obj||
|.\\Debug\\taimessageactions.obj||
|.\\Debug\\taimoveactions.obj||
|.\\Debug\\taitimeractions.obj||
|.\\Debug\\taiwaitactions.obj||
|.\\Debug\\taicollisionactions.obj||
|.\\Debug\\tekinteki.obj||
|.\\Debug\\itemMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\itemmgr.cpp|
|.\\Debug\\playerState.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\playerstate.cpp|
|.\\Debug\\pikiInf.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\pikiinf.cpp|
|.\\Debug\\memStat.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\memstat.cpp|
|.\\Debug\\demoEvent.obj||
|.\\Debug\\navi.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\navi.cpp|
|.\\Debug\\naviMgr.obj||
|.\\Debug\\gameCoreSection.obj||
|.\\Debug\\soundMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\soundmgr.cpp|
|.\\Debug\\gameStat.obj||
|.\\Debug\\resultFlag.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\resultflag.cpp|
|.\\Debug\\gameDemo.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\gamedemo.cpp|
|.\\Debug\\generatorCache.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\generatorcache.cpp|
|.\\Debug\\globalShapes.obj||
|.\\Debug\\fastGrid.obj||
|.\\Debug\\aiPerf.obj||
|.\\Debug\\creatureCollPart.obj||
|.\\Debug\\piki.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\piki.cpp|
|.\\Debug\\objectMgr.obj||
|.\\Debug\\pikiMgr.obj||
|.\\Debug\\pelletMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\pelletmgr.cpp|
|.\\Debug\\routeMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\routemgr.cpp|
|.\\Debug\\viewPiki.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\viewpiki.cpp|
|.\\Debug\\aiConstants.obj||
|.\\Debug\\panipikianimator.obj||
|.\\Debug\\creature.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\creature.cpp|
|.\\Debug\\collInfo.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\collinfo.cpp|
|.\\Debug\\searchSystem.obj||
|.\\Debug\\updateMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\updatemgr.cpp|
|.\\Debug\\radarInfo.obj||
|.\\Debug\\mapcode.obj||
|.\\Debug\\interactBattle.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\interactbattle.cpp|
|.\\Debug\\creatureStick.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\creaturestick.cpp|
|.\\Debug\\smartPtr.obj||
|.\\Debug\\itemAI.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\itemai.cpp|
|.\\Debug\\weedsItem.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\weedsitem.cpp|
|.\\Debug\\kusaItem.obj||
|.\\Debug\\ufoItem.obj||
|.\\Debug\\goalItem.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\goalitem.cpp|
|.\\Debug\\fishItem.obj||
|.\\Debug\\ufoAnim.obj||
|.\\Debug\\paniItemAnimator.obj||
|.\\Debug\\itemObject.obj||
|.\\Debug\\keyItem.obj||
|.\\Debug\\seedItem.obj||
|.\\Debug\\ropeItem.obj||
|.\\Debug\\mizuItem.obj||
|.\\Debug\\bombItem.obj||
|.\\Debug\\simpleAI.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\simpleai.cpp|
|.\\Debug\\objectTypes.obj||
|.\\Debug\\pikiheadItem.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\pikiheaditem.cpp|
|.\\Debug\\itemGem.obj||
|.\\Debug\\bugprint.obj||
|.\\Debug\\uteffect.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\uteffect.cpp|
|.\\Debug\\utkando.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\utkando.cpp|
|.\\Debug\\animPellet.obj||
|.\\Debug\\naviState.obj||
|.\\Debug\\kontroller.obj||
|.\\Debug\\odoMeter.obj||
|.\\Debug\\cPlate.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\cplate.cpp|
|.\\Debug\\aiFree.obj||
|.\\Debug\\workObject.obj||
|.\\Debug\\eventListener.obj||
|.\\Debug\\seMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\semgr.cpp|
|.\\Debug\\courseDebug.obj||
|.\\Debug\\aiAction.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aiaction.cpp|
|.\\Debug\\interactGrab.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\interactgrab.cpp|
|.\\Debug\\omake.obj||
|.\\Debug\\generator.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\generator.cpp|
|.\\Debug\\keyConfig.obj||
|.\\Debug\\plantMgr.obj||
|.\\Debug\\genActor.obj||
|.\\Debug\\genNavi.obj||
|.\\Debug\\genMapParts.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\genmapparts.cpp|
|.\\Debug\\genPellet.obj||
|.\\Debug\\genItem.obj||
|.\\Debug\\pikiInfo.obj||
|.\\Debug\\saiEvents.obj||
|.\\Debug\\dynCreature.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\dyncreature.cpp|
|.\\Debug\\seConstants.obj||
|.\\Debug\\kmath.obj||
|.\\Debug\\pikidoKill.obj||
|.\\Debug\\pikiState.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\pikistate.cpp|
|.\\Debug\\demoInvoker.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\demoinvoker.cpp|
|.\\Debug\\aiTable.obj||
|.\\Debug\\dualCreature.obj||
|.\\Debug\\pelletState.obj||
|.\\Debug\\creatureMove.obj||
|.\\Debug\\creatureCollision.obj||
|.\\Debug\\conditions.obj||
|.\\Debug\\ropeCreature.obj||
|.\\Debug\\naviDemoState.obj||
|.\\Debug\\aiCrowd.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aicrowd.cpp|
|.\\Debug\\interactPullout.obj||
|.\\Debug\\aiBore.obj||
|.\\Debug\\gmWin.obj||
|.\\Debug\\aiRandomBoid.obj||
|.\\Debug\\aiWatch.obj||
|.\\Debug\\aiEscape.obj||
|.\\Debug\\aiChase.obj||
|.\\Debug\\aiGoto.obj||
|.\\Debug\\aiPickCreature.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aipickcreature.cpp|
|.\\Debug\\aiPut.obj||
|.\\Debug\\aiFormation.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aiformation.cpp|
|.\\Debug\\aiAttack.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aiattack.cpp|
|.\\Debug\\aiShoot.obj||
|.\\Debug\\aiGuard.obj||
|.\\Debug\\aiPullout.obj||
|.\\Debug\\aiPick.obj||
|.\\Debug\\aiDecoy.obj||
|.\\Debug\\aiRope.obj||
|.\\Debug\\aiEnter.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aienter.cpp|
|.\\Debug\\aiExit.obj||
|.\\Debug\\aiBreakWall.obj||
|.\\Debug\\aiMine.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aimine.cpp|
|.\\Debug\\aiTransport.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aitransport.cpp|
|.\\Debug\\aiKinoko.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aikinoko.cpp|
|.\\Debug\\aiBridge.obj||
|.\\Debug\\aiPush.obj||
|.\\Debug\\aiRescue.obj||
|.\\Debug\\aiWeed.obj||
|.\\Debug\\aiStone.obj||
|.\\Debug\\aiBoMake.obj||
|.\\Debug\\aiBou.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\aibou.cpp|
|.\\Debug\\paniPlantAnimator.obj||
|.\\Debug\\actorMgr.obj||
|.\\Debug\\mapParts.obj||
|.\\Debug\\interactEtc.obj||
|.\\Debug\\aiActions.obj||
|.\\Debug\\formationMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_userkando\\formationmgr.cpp|
|.\\Debug\\actorAI.obj||
|.\\Debug\\actor.obj||
|.\\Debug\\HmRumbleMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_usernishimura\\hmrumblemgr.cpp|
|.\\Debug\\Boss.obj||
|.\\Debug\\BossMgr.obj||
|.\\Debug\\genBoss.obj||
|.\\Debug\\RumbleData.obj||
|.\\Debug\\HmRumbleSample.obj||
|.\\Debug\\BossCnd.obj||
|.\\Debug\\BossAnimMgr.obj||
|.\\Debug\\Mizu.obj||
|.\\Debug\\KingBack.obj||
|.\\Debug\\Pom.obj||
|.\\Debug\\Kogane.obj||
|.\\Debug\\King.obj||
|.\\Debug\\CoreNucleus.obj||
|.\\Debug\\Nucleus.obj||
|.\\Debug\\Slime.obj||
|.\\Debug\\Snake.obj||
|.\\Debug\\Spider.obj||
|.\\Debug\\BossShapeObj.obj||
|.\\Debug\\MizuAi.obj||
|.\\Debug\\PomAi.obj||
|.\\Debug\\KoganeAi.obj||
|.\\Debug\\KingBody.obj||
|.\\Debug\\KingAi.obj||
|.\\Debug\\CoreNucleusAi.obj||
|.\\Debug\\NucleusAi.obj||
|.\\Debug\\SlimeBody.obj||
|.\\Debug\\SlimeAi.obj||
|.\\Debug\\SlimeCreature.obj||
|.\\Debug\\SnakeBody.obj||
|.\\Debug\\SnakeAi.obj||
|.\\Debug\\SpiderLeg.obj||
|.\\Debug\\SpiderAi.obj||
|.\\Debug\\nscalculation.obj||
|.\\Debug\\effectMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\effectmgr.cpp|
|.\\Debug\\particleManager.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\particlemanager.cpp|
|.\\Debug\\drawProgre.obj||
|.\\Debug\\drawHiScore.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawhiscore.cpp|
|.\\Debug\\gameCredits.obj||
|.\\Debug\\gameStageClear.obj||
|.\\Debug\\gameCourseClear.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\gamecourseclear.cpp|
|.\\Debug\\drawGameInfo.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawgameinfo.cpp|
|.\\Debug\\drawGameOver.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawgameover.cpp|
|.\\Debug\\drawCountDown.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawcountdown.cpp|
|.\\Debug\\drawFinalResult.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawfinalresult.cpp|
|.\\Debug\\drawCMresult.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawcmresult.cpp|
|.\\Debug\\drawCMcourseSelect.obj||
|.\\Debug\\drawWorldMap.obj||
|.\\Debug\\tekiyamashita.obj||
|.\\Debug\\ptclGenPack.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\ptclgenpack.cpp|
|.\\Debug\\particleGenerator.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\particlegenerator.cpp|
|.\\Debug\\tekiyteki.obj||
|.\\Debug\\TAIAeffect.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taiaeffect.cpp|
|.\\Debug\\drawAccount.obj||
|.\\Debug\\drawHurryUp.obj||
|.\\Debug\\drawContainer.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawcontainer.cpp|
|.\\Debug\\zenMath.obj||
|.\\Debug\\particleLoader.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\particleloader.cpp|
|.\\Debug\\simpleParticle.obj||
|.\\Debug\\particleMdlManager.obj||
|.\\Debug\\drawMenu.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawmenu.cpp|
|.\\Debug\\menuPanelMgr.obj||
|.\\Debug\\drawCommon.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawcommon.cpp|
|.\\Debug\\drawCMbest.obj||
|.\\Debug\\alphaWipe.obj||
|.\\Debug\\P2DScreen.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\p2dscreen.cpp|
|.\\Debug\\drawOptionSave.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawoptionsave.cpp|
|.\\Debug\\drawSaveMes.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawsavemes.cpp|
|.\\Debug\\drawUfoParts.obj||
|.\\Debug\\drawWMPause.obj||
|.\\Debug\\P2DPane.obj|C:\\Development\\DolphinPiki\\plugPiki\\_userYamashita\\P2DPane.cpp|
|.\\Debug\\PUTRect.obj||
|.\\Debug\\damageEffect.obj||
|.\\Debug\\zenSys.obj||
|.\\Debug\\zenGraphics.obj||
|.\\Debug\\P2DPerspGraph.obj||
|.\\Debug\\P2DGrafContext.obj||
|.\\Debug\\effectMgr2D.obj||
|.\\Debug\\drawCMscore.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawcmscore.cpp|
|.\\Debug\\drawCMtitle.obj||
|.\\Debug\\drawMenuBase.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\drawmenubase.cpp|
|.\\Debug\\spectrumCursorMgr.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\spectrumcursormgr.cpp|
|.\\Debug\\TAIotama.obj||
|.\\Debug\\TAIusuba.obj||
|.\\Debug\\TAImiurin.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taimiurin.cpp|
|.\\Debug\\TAIhibaA.obj||
|.\\Debug\\TAIdororo.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taidororo.cpp|
|.\\Debug\\TAItamago.obj||
|.\\Debug\\TAIkabekuiC.obj||
|.\\Debug\\TAIkabekuiB.obj||
|.\\Debug\\TAIkabekuiA.obj||
|.\\Debug\\TAIbeatle.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taibeatle.cpp|
|.\\Debug\\TAImar.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taimar.cpp|
|.\\Debug\\TAItank.obj||
|.\\Debug\\bBoardColourAnim.obj||
|.\\Debug\\solidField.obj||
|.\\Debug\\TAIeffectAttack.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taieffectattack.cpp|
|.\\Debug\\zenController.obj||
|.\\Debug\\texAnim.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\texanim.cpp|
|.\\Debug\\PSUList.obj||
|.\\Debug\\P2DTextBox.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\p2dtextbox.cpp|
|.\\Debug\\P2DPicture.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\p2dpicture.cpp|
|.\\Debug\\P2DWindow.obj||
|.\\Debug\\P2DOrthoGraph.obj||
|.\\Debug\\drawSaveFailure.obj||
|.\\Debug\\yai.obj||
|.\\Debug\\TAIAmove.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taiamove.cpp|
|.\\Debug\\TAIAattack.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taiaattack.cpp|
|.\\Debug\\TAIAmotion.obj||
|.\\Debug\\TAIanimation.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\taianimation.cpp|
|.\\Debug\\TAIAreaction.obj||
|.\\Debug\\TAIAjudge.obj||
|.\\Debug\\P2DFont.obj||
|.\\Debug\\P2DStream.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\p2dstream.cpp|
|.\\Debug\\P2DPrint.obj|c:\\development\\dolphinpiki\\plugpiki\\_useryamashita\\p2dprint.cpp|
|.\\Debug\\ogTest.obj||
|.\\Debug\\ogStart.obj||
|.\\Debug\\ogTitle.obj||
|.\\Debug\\ogTutorial.obj||
|.\\Debug\\ogPause.obj||
|.\\Debug\\ogMenu.obj||
|.\\Debug\\ogFileChkSel.obj||
|.\\Debug\\ogResult.obj||
|.\\Debug\\ogSub.obj||
|.\\Debug\\ogGraph.obj||
|.\\Debug\\ogDiary.obj||
|.\\Debug\\ogMemChk.obj||
|.\\Debug\\ogTotalScore.obj||
|.\\Debug\\ogMap.obj||
|.\\Debug\\ogMessage.obj||
|.\\Debug\\ogTutorialData.obj||
|.\\Debug\\ogRader.obj||
|.\\Debug\\ogFileSelect.obj||
|.\\Debug\\ogSave.obj||
|.\\Debug\\ogMakeDefault.obj||
|.\\Debug\\ogNitaku.obj||
|.\\Debug\\ogFileDelete.obj||
|.\\Debug\\ogFileCopy.obj||
|.\\Debug\\ogCallBack.obj||
|.\\Debug\\genMapObject.obj||
|.\\Debug\\genteki.obj|c:\\development\\dolphinpiki\\plugpiki\\_usernakata\\genteki.cpp|

## plugAtxServer.dll

Program database file:
- C:\\Development\\DolphinPiki\\plugAtxServer\\Debug\\plugAtxServer.pdb

Import library file:
- C:\\Development\\DolphinPiki\\plugAtxServer\\Debug\\plugAtxServer.lib

Resource file:
- .\\Debug\\plugAtxServer.res

|ILK Object File Path|MSVC `__FILE__` Macro Expansion|
|-|-|
|.\\Debug\\attachModule.obj||
|.\\Debug\\sysNew.obj|C:\\Development\\DolphinPiki\\sysCore\\sysNew.cpp|
|.\\Debug\\atxServiceAge.obj|c:\\development\\dolphinpiki\\plugatxserver\\atxserviceage.cpp|
|.\\Debug\\atxServiceFile.obj||
|.\\Debug\\ageWinNodes.obj||
|.\\Debug\\ageWinPopup.obj||
|.\\Debug\\ageWinSections.obj||
|.\\Debug\\ageGadget.obj||
|.\\Debug\\ageGadgetBitGroup.obj||
|.\\Debug\\ageGadgetButton.obj||
|.\\Debug\\ageGadgetColour.obj||
|.\\Debug\\ageGadgetEditor.obj||
|.\\Debug\\ageGadgetLabel.obj||
|.\\Debug\\ageGadgetOptionBox.obj||
|.\\Debug\\ageGadgetString.obj||
|.\\Debug\\ageGadgetViewer.obj||
|.\\Debug\\attachPlugAtxServer.obj||
|.\\Debug\\plugAtxServer.obj||
|.\\Debug\\treeViewGadget.obj||

## plugTexConv.dll

Program database file:
- C:\\Development\\DolphinPiki\\plugTexConv\\Debug\\plugTexConv.pdb

Import library file:
- C:\\Development\\DolphinPiki\\plugTexConv\\Debug\\plugTexConv.lib

Resource file:
- .\\Debug\\plugTexConv.res

|ILK Object File Path|MSVC `__FILE__` Macro Expansion|
|-|-|
|.\\Debug\\attachModule.obj||
|.\\Debug\\sysNew.obj|C:\\Development\\DolphinPiki\\sysCore\\sysNew.cpp|
|.\\Debug\\collCreator.obj|c:\\development\\dolphinpiki\\plugtexconv\\collcreator.cpp|
|.\\Debug\\filtDmdImport.obj||
|.\\Debug\\fileTga.obj||
|.\\Debug\\attachPlugTexConv.obj||
|.\\Debug\\parameters.obj||
|.\\Debug\\plugTexConv.obj|c:\\development\\dolphinpiki\\plugtexconv\\plugtexconv.cpp|

## filterDvw

Program database file:
- C:\\Development\\DolphinPiki\\filterDVW\\Debug\\filterDvw.pdb

Import library file:
- C:\\Development\\DolphinPiki\\filterDVW\\Debug\\filterDvw.lib

|ILK Object File Path|MSVC `__FILE__` Macro Expansion|
|-|-|
|.\\Debug\\attachModule.obj||
|.\\Debug\\sysNew.obj|C:\\Development\\DolphinPiki\\sysCore\\sysNew.cpp|
|.\\Debug\\dvwAnimFrame.obj||
|.\\Debug\\dvwHeader.obj||
|.\\Debug\\dvwMaterial.obj|C:\\Development\\DolphinPiki\\filterDVW\\dvwMaterial.cpp|
|.\\Debug\\dvwModelData.obj||
|.\\Debug\\dvwPicData.obj||
|.\\Debug\\attachFilterDvw.obj||
|.\\Debug\\filtDvwParser.obj||

## filterJmp

Program database file:
- C:\\Development\\DolphinPiki\\filterJMP\\Debug\\filterJmp.pdb

Import library file:
- C:\\Development\\DolphinPiki\\filterJMP\\Debug\\filterJmp.lib

|ILK Object File Path|MSVC `__FILE__` Macro Expansion|
|-|-|
|.\\Debug\\attachModule.obj||
|.\\Debug\\sysNew.obj|C:\\Development\\DolphinPiki\\sysCore\\sysNew.cpp|
|.\\Debug\\attachFilterJmp.obj||
|.\\Debug\\filtJmpParser.obj||
