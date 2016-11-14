Our Teams believes in shipping quality product, therefore we always ensure that all the features or bug fixes made to this project are well tested.

We have added CI integration to our project to make sure that we achived a disired coverage on our code base. Any PR that is not well tested will not be merged. Therefore it is important for you to make sure that you code is well tested before making a PR.

## Testing
Our testing enviroment consist of Docker, gulp, mocha and Chai. We are using this tools to provide automated tests both locally and on Travis CI. 

Our tests are located in the `test` folder. They are divided into behavior and unit tests.

### Behavior
This tests are used to test the bebavour of the module when exposed to diffrent scenarios. This might inlude no role, no rules etc. This are meant to ensure that this module will provide accurate response in a given scenario.

```js
context('When config file path is specified', function() {
    it('Should return a map of the ACL rules', function() {
      rules = acl.config({
        filename: 'config/config.json',
        path: 'tests'
      });

      let permissions = rules.get('user');
      assert(rules);
      assert(typeof rules, 'object');
      assert(Array.isArray(permissions), true);
      assert(permissions.length, 1);
    });
  });


```
### Unit.

This are test cases that test individual methods used in this module.
```js
describe('Utils.whenGlobAndActionAllow', function() {
  context('When the Methods are a string', function() {
    it('should call next when method is string and *', function() {
        utils.whenGlobAndActionAllow(res, next, null, '*');
        let data = res._getData();
        assert(data, true);
        expect(data).to.be.an('object');
        assert.deepEqual(data, response.success);
      });
    });
});

```

## What do I need?
To effectively excute local tesing you will be required to install docker client on your local machine. Refer to docker installation guide fo your specific OS.

## How do I run the tests?

After installing docler client, You can run tests by running
```bash
$ npm run test-dev
```
This command will buind the docker image and run the tests in it. If you are running this  command for the first time it might take a while.