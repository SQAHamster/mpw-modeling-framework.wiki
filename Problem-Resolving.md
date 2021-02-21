This page is about several problems, which occured in development.
The applied solutions / workarounds are stated.

## Eclipse / MWE

### Genmodel not correctly registered

**Symptom:** Nullpointer Exception when running MWE, e.g. in a method findGenModel.
**Reason:** An Ecore model cannot be found by the Standalone setup, e.g. since it is linked by `platform:/plugin` and no special uri-mapping is defined.
**Soluation:** Give the MWE2 Workflow more information, e.g. an uri-mapping

```
bean = org.eclipse.emf.mwe.utils.StandaloneSetup { 
    platformUri="${rootPath}"
    scanClassPath = true
    uriMap = {
        from = "platform:/plugin/de.unistuttgart.iste.sqa.mpw.modeling.mpw/model/MiniProgrammingWorld.ecore"
        to = "platform:/resource/de.unistuttgart.iste.sqa.mpw.modeling.mpw/model/MiniProgrammingWorld.ecore"
    }
}
```