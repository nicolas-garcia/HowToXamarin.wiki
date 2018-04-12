# Background Service Android
Quelques liens vers mes recherches pour Android.

## Background service
Des liens vers des ressources à propos des services d'arrière-plan. Comment les choisir et les mettre en place.

- [Choisir un scheduler](https://www.bignerdranch.com/blog/choosing-the-right-background-scheduler-in-android/)
- [Exécuter une tâche périodique](https://guides.codepath.com/android/Repeating-Periodic-Tasks)
- [Doc Android sur les `Background Tasks`](https://developer.android.com/training/best-background.html)
- [Doc Android pour `AlarmManager`](https://developer.android.com/reference/android/app/AlarmManager.html)
- [Utiliser `AlarmManager` pour les tâches périodiques](https://guides.codepath.com/android/Starting-Background-Services#using-with-alarmmanager-for-periodic-tasks)
- [Le `JobScheduler`](https://developer.xamarin.com/samples/monodroid/android5.0/JobScheduler/)
- [Doc Microsoft sur les `Foreground Services`](https://docs.microsoft.com/en-us/xamarin/android/app-fundamentals/services/foreground-services)
- [Exemple par Xamarin sur les `Foreground Services`](https://developer.xamarin.com/samples/monodroid/ApplicationFundamentals/ServiceSamples/ForegroundServiceDemo/)
- Le [mode Doze](https://developer.android.com/training/monitoring-device-state/doze-standby.html) d'Android expliqué
- [Un article résumant un peu tout et présentant des solutions](https://developer.zebra.com/community/home/blog/2017/05/04/keeping-your-application-running-when-the-device-wants-to-sleep)
- [Firebase JobDispatcher](https://github.com/firebase/firebase-jobdispatcher-android#user-content-firebase-jobdispatcher-)

### Solution retenue
Au final, la ressource la plus intéressante était [l'article résumant un peu tout](https://developer.zebra.com/community/home/blog/2017/05/04/keeping-your-application-running-when-the-device-wants-to-sleep).

1. Un service de type `Android.App.Service`, déclaré en tant que `ForegroundService` sur android 8.0+
0. Un `HandlerThread` avec une priorité `Background`
0. Un `Handler` utilisant le précédent `HandlerThread.Looper`
0. Un `WakeLock Partial` est acquis auprès du `PowerManager`
0. Toute les 5 secondes, une callback est exécuté effectuant un check est fait pour savoir si il faut envoyer un message via  `AlarmService.SendPeriodicMessage()` puis elle programme une autre callback pour dans 5 secondes via `Handler.PostDelayed()`

### Réserves
- Malgré cette solution, certains device (Huawei) rentrent quand même en mode Doze. Pour y remédier, il faut s'attacher au GPS, ça l'empêche de basculer en mode Doze. Après 60 minutes de WakeLock, Huawei semble tuer quand même l'application  
Piste de résolution de ce problème [ici](https://stackoverflow.com/questions/39954822/battery-optimizations-wakelocks-on-huawei-emui-4-0)
- Sur mon One Plus 5, avec Android 8.0, la solution ne semble pas stable non plus

# iOS
Quelques liens vers mes recherches pour iOS.

### Application en Background

Sur iOS, toutes les applications ne peuvent pas tourner indéfiniment en arrière plan. Pour avoir ce privilège, il faut :

- Jouer du contenu audible en arrière plan, tel qu'un lecteur musical
- Enregister de l'audio en arrière plan
- Garder l'utilisateur informé de sa position à tout moment, tel une application de navigation
- Une application de VoIP
- Une application qui a besoin de télécharger et traiter du contenu régulièrement
- Une application qui reçoit des mise à jour régulières d'un accessoire externe

[Source](https://developer.apple.com/library/content/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html#//apple_ref/doc/uid/TP40007072-CH4-SW4)


Dans cette liste, nous sommes éligible à 2 items : 
- Garder l'utilisateur informé de sa position
- Recevoir des mise à jour régulière d'un accessoire externe (BLE)

Malheureusement, une application ne peut pas tourner indéfiniment en arrière plan sans rien faire, un [watchdog](https://docs.microsoft.com/en-us/xamarin/ios/app-fundamentals/backgrounding/ios-backgrounding-techniques/ios-backgrounding-with-tasks#performing-tasks-during-didenterbackground) veille au grain et tue tout ce qui bouge depuis plus de 600 secondes.

Les choix offerts par iOS pour une tâche périodique en arrière plan sont :
- [Les tâches opportunistes](https://docs.microsoft.com/fr-fr/xamarin/ios/app-fundamentals/backgrounding/ios-backgrounding-techniques/ios-backgrounding-with-tasks#background_tasks_in_iOS_7) : équivalent du mode Doze sur Android, le système prévoit des plages de "maintenance" pendant lesquelles les applications en fond sont autorisée à effectuer des actions.
- [Les services de transfert en arrière plan](https://docs.microsoft.com/fr-fr/xamarin/ios/app-fundamentals/backgrounding/ios-backgrounding-techniques/ios-backgrounding-with-tasks#background-transfers) : En gros, télécharger/envoyer un fichier.
- [Intervalles déterminé par le système](https://docs.microsoft.com/fr-fr/xamarin/ios/app-fundamentals/backgrounding/ios-backgrounding-techniques/updating-an-application-in-the-background#background_fetch) : L'application est réveillée à des intervalles définis par le système afin d'effectuer ses opérations.
- [Notification push](https://docs.microsoft.com/fr-fr/xamarin/ios/app-fundamentals/backgrounding/ios-backgrounding-techniques/updating-an-application-in-the-background#remote_notifications) : L'application est réveillée par une notification push provenant d'APN. La notification peut être silencieuse et ne rien afficher à l'utilisateur.

En conclusion, la seule solution qu'il nous reste est la notification push.
Petit détail, Apple se réserve le droit de limiter le nombre de notifications transmises via leurs serveurs APN. Cette limite est aujourd'hui inconnue.