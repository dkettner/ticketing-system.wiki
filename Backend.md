###
## API Specification
###

Unfortunately it is not possible to render the specification inside this wiki.

Please check out the full API specification in a dynamic UI over at [Swagger](https://app.swaggerhub.com/apis-docs/dkettner/ticketing-system/0.2.0).

<br>

###
## Changing Permissions
###

Please read about how permissions work in the dedicated section about [authorization](security#authorization).

To change the permissions required for a specific task or query, go the application service of the related aggregate. This is where the system checks if a user is allowed to do what they want to do.
Change the specified condition in the @PreAuthorize annotation to adjust the required permissions. Beware of the twisted syntax of [SpEL](https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/expressions.html).

In this example we will change the required permission for changing the details (name and description) of a project. The code below shows that normally only project admins are allowed to patch a project. 

```
@PreAuthorize("hasAuthority('ROLE_PROJECT_ADMIN_'.concat(#id))")
public void patchProjectById(UUID id, ProjectPatchDto projectPatchDto) {
    projectDomainService.patchProjectById(
        id,
        projectPatchDto.getName(),
        projectPatchDto.getDescription()
    );
}
```

To also enable regular project members to patch a project, we will first change the 'hasAuthority'-directive to its plural counterpart 'hasAnyAuthority'. Then we will add 'ROLE_PROJECT_MEMBER_XXXXXX' to the list of possible authorities. This should look like this:

```
@PreAuthorize("hasAnyAuthority(" +
    "'ROLE_PROJECT_ADMIN_'.concat(#id), " +
    "'ROLE_PROJECT_MEMBER_'.concat(#id))")
public void patchProjectById(UUID id, ProjectPatchDto projectPatchDto) {
    projectDomainService.patchProjectById(
        id,
        projectPatchDto.getName(),
        projectPatchDto.getDescription()
    );
}
```

In theory it is possible to build a complex condition with multiple checks completely independent of authorities and roles. But debugging these conditions can quickly become a nightmare so try to keep it simple by checking for specific roles. You could also add new roles if the already existing ones do not cover your needs.

<br>

###
## Adding Roles
###

adding roles
