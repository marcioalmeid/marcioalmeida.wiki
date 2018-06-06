**RequestDispatcher**

The RequestDispatcher is responsible for redirect HTTP request to the methods of controllers
In Spring MVC you need to specify the mapping between the request and handle methods.

## @RequestMapping

This annotation can be used to in a class or methods of the controller. We can specify request path or pattern onto a controller in different levels to make mappings more specific.
Example applied to a class and two methods:
´
@RestController

@RequestMapping("/home")

public class IndexController {

    @RequestMapping("/")

    String get() {

        //mapped to hostname:port/home/

        return "Hello from get";

    }

    @RequestMapping("/index")

    String index() {

        //mapped to hostname:port/home/index/

        return "Hello from index";

    }

}
`

Note that in this case all request to /home will be handled by get(), in another hand, all request to /home/index will be treated by index().


***

## @RequestingMapping with multiples URIs

You can add multiples URIs, with a list of values like:
´
@RestController

@RequestMapping("/home")

public class IndexController {

    @RequestMapping(value = {

        "",

        "/page",

        "page*",

        "view/*,**/msg"

    })

    String indexMultipleMapping() {

        return "Hello from index multiple mapping.";

    }

}
´
Note we can use patterns like wildcards and ant-style paths, this means all these requests:
[Your URL]/home

[Your URL]/home/page

[Your URL]/home/pageabc

[Your URL]/home/view

[Your URL]/home/view/view

Will be treated by indexMultipleMapping().

***


**References**

https://dzone.com/articles/using-the-spring-requestmapping-annotation
