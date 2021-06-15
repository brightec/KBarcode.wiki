# Troubleshooting

## Android Support Library Version

_Affects library versions pre 1.3.0_

If you are using AndroidX dependencies, this shouldn't cause an issue. If you have dependency on `com.android.support`, then you may experience a conflict. The library depends on `com.google.firebase:firebase-ml-vision`, which in turn has dependencies on `com.android.support`. You should be able to safely ignore this warning, and the dependency conflict will resolve itself at build time. You can also manually resolve the conflict, for example:
```
android {

//    ...

    configurations.all {
        resolutionStrategy.force 'com.android.support:appcompat-v7:$version'
    }
}
```
