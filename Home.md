# ATTENTION!

If something goes wrong...

1. Check current **tk-core** version, it must be at least **0.18.164** (config/core/core_api.yml)

2. Delete directory **%APPDATA%/Roaming/Adobe/CEP/extensions/com.sg.basic.adobe** and retry to start Premiere from the Shotgun Desktop App.

# Draft configuration of tk-premiere

1. Go to **{config}/core/schema/local/sequences/sequence/shot/task/work/**

1. Clone **photoshop** directory and rename it to **premiere**. This **premiere** directory shall contain **snapshot** subdirectory that has a **placeholder** file within.

    ```
    premiere
        snapshots
            placeholder
    ```

1. Create file **{config}/core/schema/local/sequences/sequence/shot/task/work/premiere.yml** containing

    ```yaml
    # the type of dynamic content
    type: "static"

    # defer creation and only create this folder when Premiere starts
    defer_creation: "tk-premiere"
    ```
1. Repeat the above steps for **../assets/asset_type/asset/..** and all necessary contexts.

1. Add `Premiere Project` item to Shotgun's **Published File Types** page.

1. Add `Adobe Premiere Pro CC` to Shotgun's **Software** page. Upload the **Pr** icon.

1. Add the following to **{config}/core/templates.yml**

    ```yaml
    #
    # Premiere
    #
    shot_publish_area_premiere:
        definition: '@shot_root/publish/premiere'
    premiere_shot_publish:
        definition: '@shot_root/publish/premiere/{name}.v{version}.prproj'

    premiere_shot_work:
        definition: '@shot_root/work/premiere/{name}.v{version}.prproj'
    shot_work_area_premiere:
        definition: '@shot_root/work/premiere'

    premiere_shot_snapshot:
        definition: '@shot_root/work/premiere/snapshots/{name}.v{version}.{timestamp}.prproj'

    premiere_project_work:
        definition: 'editorial/work/premiere/{name}.v{version}.prproj'
    project_work_area_premiere:
        definition: 'editorial/work/premiere'

    premiere_project_publish:
        definition: 'editorial/publish/premiere/{name}.v{version}.prproj'
    project_publish_area_premiere:
        definition: 'editorial/publish/premiere'
    ```

1. Open **{core}/env/project.yml**.

   Insert the following line into the `includes:` section:

    ```yaml
    - ./includes/settings/tk-premiere.yml
    ```

   Insert the following line into the `engines:` section:

    ```yaml
    tk-premiere: "@settings.tk-premiere.project"
    ```

1. Open **{core}/env/shot.yml**.

   Insert the following line into the `includes:` section:

    ```yaml
    - ./includes/settings/tk-premiere.yml
    ```

   Insert the following line into the `engines:` section:

    ```yaml
    tk-premiere: "@settings.tk-premiere.shot"
    ```

1. Open **{core}/env/shot_step.yml**.

   Insert the following line into the `includes:` section:

    ```yaml
    - ./includes/settings/tk-premiere.yml
    ```

   Insert the following line into the `engines:` section:

    ```yaml
    tk-premiere: "@settings.tk-premiere.shot_step"
    ```

1. Repeat the above step for all necessary contexts.

1. Open **{config}/env/includes/engine_locations.yml** and configure location of the **tk-premiere** engine according to your needs (the following code are just an example, use your own description and data):

    ```yaml
    # Premiere
    engines.tk-premiere.location:
      type: shotgun
      entity_type: CustomNonProjectEntity03
      id: 4
      field: sg_uploaded_engine
      version: 158479

    ```

1. Open **{config}/env/includes/frameworks.yml** and configure same reference to the Premiere-enabled Adobe extension (bridge) both for **tk-framework-adobe** and for [**tk-framework-adobe-ppro**](https://github.com/Vintata/tk-framework-adobe-ppro/wiki/) (as shown in the example below):

    ```yaml
    # adobe - Common functionality for adobe products
      tk-framework-adobe_v1.x.x:
        location:
          # version: v1.0.2
          # type: app_store
          # name: tk-framework-adobe
          type: shotgun
          entity_type: CustomNonProjectEntity02
          id: 38
          field: sg_uploaded_frameworks
          version: 158660

      # adobe-ppro - Common functionality for adobe products with Premiere Pro patch
      tk-framework-adobe-ppro_v1.x.x:
        location:
          type: shotgun
          entity_type: CustomNonProjectEntity02
          id: 38
          field: sg_uploaded_frameworks
          version: 158660
    ```

1. Insert `- "*Premiere*"`into the `- matches:` section of **{config}/env/includes/settings/tk-desktop.yml**.

1. Add the following lines to **{config}/env/includes/settings/tk-multi-loader2.yml**:

    ```yaml
    # premiere
    settings.tk-multi-loader2.premiere:
      action_mappings:
    #    After Effects Project: [import]
        Premiere Project: [import]
        Photoshop Image: [import]
        Rendered Image: [import]
        Image: [import]
        Texture: [import]
      entities:
      - caption: Assets
        entity_type: Asset
        filters:
        - [project, is, '{context.project}']
        hierarchy: [sg_asset_type, code]
      - caption: Shots
        entity_type: Shot
        filters:
        - [project, is, '{context.project}']
        hierarchy: [sg_sequence, code]
      - caption: My Tasks
        entity_type: Task
        filters:
        - [task_assignees, is, '{context.user}']
        - [project, is, '{context.project}']
        hierarchy: [entity, content]
      actions_hook: "{engine}/tk-multi-loader2/basic/scene_actions.py"
      publish_filters: [["sg_status_list", "is_not", null]]
      location: "@apps.tk-multi-loader2.location"
    ```

1. Add the following lines to **{config}/env/includes/settings/tk-multi-publish2.yml**:

    ```yaml
    # ---- Premiere

    # asset step
    settings.tk-multi-publish2.premiere.asset_step:
      collector: "{self}/collector.py:{engine}/tk-multi-publish2/basic/collector.py"
      collector_settings:
          Work Template: premiere_asset_work
      publish_plugins:
      - name: Begin file versioning
        hook: "{engine}/tk-multi-publish2/basic/start_version_control.py"
        settings: {}
      - name: Publish to Shotgun
        hook: "{self}/publish_file.py:{engine}/tk-multi-publish2/basic/publish_document.py"
        settings:
            Publish Template: premiere_asset_publish
      help_url: *help_url
      location: "@apps.tk-multi-publish2.location"

    # shot_step
    settings.tk-multi-publish2.premiere.shot_step:
      collector: "{self}/collector.py:{engine}/tk-multi-publish2/basic/collector.py"
      collector_settings:
          Work Template: premiere_shot_work
      publish_plugins:
      - name: Begin file versioning
        hook: "{engine}/tk-multi-publish2/basic/start_version_control.py"
        settings: {}
      - name: Publish to Shotgun
        hook: "{self}/publish_file.py:{engine}/tk-multi-publish2/basic/publish_document.py"
        settings:
            Publish Template: premiere_shot_publish
      help_url: *help_url
      location: "@apps.tk-multi-publish2.location"
    ```

1. Add the following lines to **{config}/env/includes/settings/tk-multi-shotgunpanel.yml**:

    ```yaml
    # premiere 
    settings.tk-multi-shotgunpanel.premiere:
      action_mappings:
        PublishedFile:
        - actions: [import]
          filters: {published_file_type: Premiere Project}
        - actions: [import]
          filters: {published_file_type: Photoshop Image}
        - actions: [import]
          filters: {published_file_type: Rendered Image}
        - actions: [import]
          filters: {published_file_type: Image}
        - actions: [import]
          filters: {published_file_type: Texture}
        Task:
        - actions: [assign_task, task_to_ip]
          filters: {}
        Version:
        - actions: [quicktime_clipboard, sequence_clipboard, add_to_playlist]
          filters: {}
      actions_hook: "{engine}/tk-multi-shotgunpanel/basic/scene_actions.py"
      location: "@apps.tk-multi-shotgunpanel.location"
    ```

1. Add the following lines to **{config}/env/includes/settings/tk-multi-snapshot.yml**:

    ```yaml
    # ---- Premiere
    # asset step
    settings.tk-multi-snapshot.premiere.asset_step:
      template_snapshot: premiere_asset_snapshot
      template_work: premiere_asset_work
      hook_scene_operation: "{engine}/tk-multi-snapshot/basic/scene_operation.py"
      location: "@apps.tk-multi-snapshot.location"

    # shot step
    settings.tk-multi-snapshot.premiere.shot_step:
      template_snapshot: premiere_shot_snapshot
      template_work: premiere_shot_work
      hook_scene_operation: "{engine}/tk-multi-snapshot/basic/scene_operation.py"
      location: "@apps.tk-multi-snapshot.location"
    ```

1. Add the following lines to **{config}/env/includes/settings/tk-multi-workfiles2.yml**:

    ```yaml
    # project
    settings.tk-multi-workfiles2.premiere:
      template_publish: premiere_project_publish
      template_publish_area: project_publish_area_premiere
      template_work: premiere_project_work
      template_work_area: project_work_area_premiere
      entities:
      - caption: Assets
        entity_type: Asset
        hierarchy: [sg_asset_type, code]
        filters:
        sub_hierarchy:
          entity_type: Task
          filters:
          link_field: entity
          hierarchy: [step]
      - caption: Shots
        entity_type: Shot
        filters:
        hierarchy: [sg_sequence, code]
        sub_hierarchy:
          entity_type: Task
          filters:
          link_field: entity
          hierarchy: [step]
      hook_scene_operation: "{engine}/tk-multi-workfiles2/basic/scene_operation.py"
      location: "@apps.tk-multi-workfiles2.location"

    # shot_step
    settings.tk-multi-workfiles2.premiere.shot_step:
      template_publish: premiere_shot_publish
      template_publish_area: shot_publish_area_premiere
      template_work: premiere_shot_work
      template_work_area: shot_work_area_premiere
      entities:
      - caption: Assets
        entity_type: Asset
        hierarchy: [sg_asset_type, code]
        filters:
        sub_hierarchy:
          entity_type: Task
          filters:
          link_field: entity
          hierarchy: [step]
      - caption: Shots
        entity_type: Shot
        filters:
        hierarchy: [sg_sequence, code]
        sub_hierarchy:
          entity_type: Task
          filters:
          link_field: entity
          hierarchy: [step]
      hook_scene_operation: "{engine}/tk-multi-workfiles2/basic/scene_operation.py"
      location: "@apps.tk-multi-workfiles2.location"
    ```

1. Create **{config}/env/includes/settings/tk-premiere.yml** and with the following content:

    ```yaml
    includes:
    - ../app_locations.yml
    - ../engine_locations.yml
    - ./tk-multi-loader2.yml
    - ./tk-multi-publish2.yml
    - ./tk-multi-screeningroom.yml
    - ./tk-multi-shotgunpanel.yml
    - ./tk-multi-snapshot.yml
    - ./tk-multi-workfiles2.yml

    ################################################################################

    ## project
    settings.tk-premiere.project:
      apps:
        tk-multi-about:
          location: "@apps.tk-multi-about.location"
        tk-multi-pythonconsole:
          location: "@apps.tk-multi-pythonconsole.location"
        tk-multi-screeningroom: "@settings.tk-multi-screeningroom.rv"
        tk-multi-shotgunpanel: "@settings.tk-multi-shotgunpanel.premiere"
        tk-multi-workfiles2: "@settings.tk-multi-workfiles2.premiere"
        #tk-multi-workfiles2: "@settings.tk-multi-workfiles2.launch_at_startup"
      shelf_favorites:
        - {app_instance: tk-multi-workfiles2, name: File Open...}
        - {app_instance: tk-multi-workfiles2, name: File Save...}
      location: '@engines.tk-premiere.location'

    ## shot
    settings.tk-premiere.shot:
      apps:
        tk-multi-about:
          location: "@apps.tk-multi-about.location"
        tk-multi-pythonconsole:
          location: "@apps.tk-multi-pythonconsole.location"
        tk-multi-screeningroom: "@settings.tk-multi-screeningroom.rv"
        tk-multi-shotgunpanel: "@settings.tk-multi-shotgunpanel.premiere"
        tk-multi-workfiles2: "@settings.tk-multi-workfiles2.premiere"
      shelf_favorites:
        - {app_instance: tk-multi-workfiles2, name: File Open...}
        - {app_instance: tk-multi-workfiles2, name: File Save...}
      location: '@engines.tk-premiere.location'

    ## shot_step
    settings.tk-premiere.shot_step:
      apps:
        tk-multi-about:
          location: "@apps.tk-multi-about.location"
        tk-multi-pythonconsole:
          location: "@apps.tk-multi-pythonconsole.location"
        tk-multi-loader2: "@settings.tk-multi-loader2.premiere"
        tk-multi-publish2: "@settings.tk-multi-publish2.premiere.shot_step"
        tk-multi-screeningroom: "@settings.tk-multi-screeningroom.rv"
        tk-multi-shotgunpanel: "@settings.tk-multi-shotgunpanel.premiere"
        tk-multi-snapshot: "@settings.tk-multi-snapshot.premiere.shot_step"
        tk-multi-workfiles2: "@settings.tk-multi-workfiles2.premiere.shot_step"
      shelf_favorites:
        - {app_instance: tk-multi-workfiles2, name: File Open...}
        - {app_instance: tk-multi-snapshot, name: Snapshot...}
        - {app_instance: tk-multi-workfiles2, name: File Save...}
        - {app_instance: tk-multi-publish2, name: Publish...}
      location: '@engines.tk-premiere.location'
    ```

_to be continued_

