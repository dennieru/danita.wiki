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

`$state.go('main.channels');`