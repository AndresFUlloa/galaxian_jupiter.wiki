```plantuml
@startuml

package "src" {
    package "ecs" {
        [c_input_command.py]
        [c_velocity.py]
        [c_animation.py]
        [c_surface.py]
        [c_transform.py]
        
        package "components.tags" {
            [c_tag_player.py]
            [c_tag_enemy.py]
        }
    }

    package "systems" {
        [s_input.py]
        [s_flashing_text.py]
        [s_player_boundaries.py]
        [s_animation.py]
        [s_movement.py]
        [s_rendering.py]
        [s_enemies_bounce.py]
    }

    package "game" {
        [play_scene.py]
    }

    package "utilities" {
        [config_loader.py]
    }

    package "create" {
        [prefab_creator.py]
        [prefab_creator_interface.py]
        [prefab_creator_play.py]
    }

    package "engine" {
        package "scenes" {
            [scene.py]
        }
        [game_engine.py]
        [service_locator.py]

        package "services" {
            [sounds_service.py]
            [image_service.py]
            [fonts_service.py]
        }
    }
}

@enduml
```