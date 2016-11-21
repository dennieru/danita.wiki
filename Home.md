# ROUTING
# config.route
`(function () {
    'use strict';

    angular
        .module('dnt.pets')
        .run(appRun);

    appRun.$inject = ['routeFactory'];

    /* @ngInject */
    function appRun(routeFactory) {
        routeFactory.configureRoutes(getRoutes());
    }

    function getRoutes() {
        return [{
            state: 'pets',
            config: {
                url: '/pets',
                templateUrl: 'components/pets/pets.html',
                controller: 'PetsCtrl',
                controllerAs: 'vm'
            }
        }];
    }

})();`

`$state.go('pets');`

# EMOJIS for commits
:smiley_cat:
:smile_cat:
:heart_eyes_cat:
:kissing_cat:
:smirk_cat:
:scream_cat:
:crying_cat_face:
:joy_cat:
:pouting_cat:

:see_no_evil:
:hear_no_evil:
:speak_no_evil:

:dog:
:cat:
:mouse:
:hamster:
:rabbit:
:wolf:
:frog:
:tiger:
:koala:
:bear:
:pig:
:cow:
:boar:
:monkey_face:
:monkey:
:horse:
:hatched_chick:
:chicken:
:turtle:
:penguin:
:fish:
:tropical_fish:
:rabbit2:
:goat:
:dog2:
:rooster:
:pig2:
:ox:
:dragon:
:poodle:
:blowfish:
:cow2:
:cat2: