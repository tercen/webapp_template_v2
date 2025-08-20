# webapp_template_v2
Base WebApp code structure to be further expanded with screens and otehr functionality. 



##### Useful commands

* Run locally
```bash
flutter run  --web-hostname 127.0.0.1 --web-port 12888 -d web-server --dart-define PROJECT_ID=b53e61586e288535dbb1499597051e09
```


* Test build
```bash
flutter build web --profile --dart-define=Dart2jsOptimization=O0 
```

* Fetch changes in packages
```bash
flutter packages upgrade && flutter packages get
```