# Repository map export

- Implementation: rust
- Examined source: "C:\\Users\\BiuroEdukey\\DEV\\COURSES\\coderslab-github-copilot-2026-12-en.worktrees\\legacy-codebase-workflow-visualization"
- Examined revision: "e5f209b43e90019c3eeb00e493014a4b82f4309b"; dirty working copy: True
- Candidates seen: 138
- Files selected / parsed: 136 / 98
- Definitions found / selected: 233 / 233
- Captured definitions omitted: 0
- Selection mode / rendering: ranked / compact
- Requested coverage: none
- Requested maximum definitions: none
- Effective maximum definitions: 233
- Actual captured-definition coverage: 100%
- Selection limit reached: no
- Declaration snippets clipped: 0
- Map budget: 16384 estimated tokens
- Truncated: no; exclusions, unsupported files and parse failures still limit coverage
- Skipped entries / parse failures: 2 / 0
- Original generation wall time: 1.015 seconds (measured subprocess wall time)
- Raw content: 24072 Unicode characters, 24104 UTF-8 bytes, approximately 6018 tokens
- Whole annotated report: approximately 6431 tokens
- Token estimator: ceil(Unicode characters / 4); a size estimate, not a model tokenizer
- Raw map SHA-256: 12f097ca612216273f126e0b728b766e1d5716599d204fc57ae3360e9ccdc489
- Evidence sidecars: "artifacts/todoapp-src.rust/todoapp-src.rust.raw.md", "artifacts/todoapp-src.rust/todoapp-src.rust.meta.json", "artifacts/todoapp-src.rust/todoapp-src.rust.inventory.json"

Generation status complete means the selected map was published, not that every repository file or relationship was analyzed. Read the sidecars for scope, skips, parser failures and the original working-copy fingerprint.

---

# Repository map

## app/src/AppHost/Extensions.cs

L1: internal static class AspireExtensions
L2: {
L3: public static IResourceBuilder<T> WithAspNetCoreEnvironment<T>(this IResourceBuilder<T> builder) 
L4: where T : IResourceWithEnvironment
L5: {

## app/src/Application/Common/Behaviours/AuthorizationBehaviour.cs

L8: public class AuthorizationBehaviour<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse> 
L9: where TRequest : notnull
L10: {
L22: public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
L23: {

## app/src/Application/Common/Behaviours/LoggingBehaviour.cs

L7: public class LoggingBehaviour<TRequest> : IRequestPreProcessor<TRequest>
L8: where TRequest : notnull
L9: {
L21: public async Task Process(TRequest request, CancellationToken cancellationToken)
L22: {

## app/src/Application/Common/Behaviours/PerformanceBehaviour.cs

L7: public class PerformanceBehaviour<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
L8: where TRequest : notnull
L9: {
L27: public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
L28: {

## app/src/Application/Common/Behaviours/UnhandledExceptionBehaviour.cs

L5: public class UnhandledExceptionBehaviour<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
L6: where TRequest : notnull
L7: {
L15: public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
L16: {

## app/src/Application/Common/Behaviours/ValidationBehaviour.cs

L5: public class ValidationBehaviour<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
L6: where TRequest : notnull
L7: {
L15: public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
L16: {

## app/src/Application/Common/Exceptions/ForbiddenAccessException.cs

L3: public class ForbiddenAccessException : Exception
L4: {

## app/src/Application/Common/Exceptions/ValidationException.cs

L5: public class ValidationException : Exception
L6: {

## app/src/Application/Common/Interfaces/IApplicationDbContext.cs

L5: public interface IApplicationDbContext
L6: {
L11: Task<int> SaveChangesAsync(CancellationToken cancellationToken);

## app/src/Application/Common/Interfaces/IIdentityService.cs

L5: public interface IIdentityService
L6: {
L7: Task<string?> GetUserNameAsync(string userId);
L9: Task<bool> IsInRoleAsync(string userId, string role);
L11: Task<bool> AuthorizeAsync(string userId, string policyName);
L13: Task<(Result Result, string UserId)> CreateUserAsync(string userName, string password);
L15: Task<Result> DeleteUserAsync(string userId);

## app/src/Application/Common/Interfaces/IUser.cs

L3: public interface IUser
L4: {

## app/src/Application/Common/Models/LookupDto.cs

L5: public class LookupDto
L6: {
L11: private class Mapping : Profile
L12: {

## app/src/Application/Common/Models/Result.cs

L3: public class Result
L4: {
L15: public static Result Success()
L16: {
L20: public static Result Failure(IEnumerable<string> errors)
L21: {

## app/src/Application/Common/Security/AuthorizeAttribute.cs

L6: [AttributeUsage(AttributeTargets.Class, AllowMultiple = true, Inherited = true)]
L7: public class AuthorizeAttribute : Attribute
L8: {

## app/src/Application/DependencyInjection.cs

L7: public static class DependencyInjection
L8: {
L9: public static void AddApplicationServices(this IHostApplicationBuilder builder)
L10: {

## app/src/Application/TodoItems/Commands/CreateTodoItem/CreateTodoItem.cs

L13: public class CreateTodoItemCommandHandler : IRequestHandler<CreateTodoItemCommand, int>
L14: {
L22: public async Task<int> Handle(CreateTodoItemCommand request, CancellationToken cancellationToken)
L23: {

## app/src/Application/TodoItems/Commands/CreateTodoItem/CreateTodoItemCommandValidator.cs

L3: public class CreateTodoItemCommandValidator : AbstractValidator<CreateTodoItemCommand>
L4: {

## app/src/Application/TodoItems/Commands/DeleteTodoItem/DeleteTodoItem.cs

L7: public class DeleteTodoItemCommandHandler : IRequestHandler<DeleteTodoItemCommand>
L8: {
L16: public async Task Handle(DeleteTodoItemCommand request, CancellationToken cancellationToken)
L17: {

## app/src/Application/TodoItems/Commands/UpdateTodoItem/UpdateTodoItem.cs

L14: public class UpdateTodoItemCommandHandler : IRequestHandler<UpdateTodoItemCommand>
L15: {
L23: public async Task Handle(UpdateTodoItemCommand request, CancellationToken cancellationToken)
L24: {

## app/src/Application/TodoItems/Commands/UpdateTodoItem/UpdateTodoItemCommandValidator.cs

L3: public class UpdateTodoItemCommandValidator : AbstractValidator<UpdateTodoItemCommand>
L4: {

## app/src/Application/TodoItems/Commands/UpdateTodoItemDetail/UpdateTodoItemDetail.cs

L17: public class UpdateTodoItemDetailCommandHandler : IRequestHandler<UpdateTodoItemDetailCommand>
L18: {
L26: public async Task Handle(UpdateTodoItemDetailCommand request, CancellationToken cancellationToken)
L27: {

## app/src/Application/TodoItems/EventHandlers/LogTodoItemCompleted.cs

L6: public class LogTodoItemCompleted : INotificationHandler<TodoItemCompletedEvent>
L7: {
L15: public Task Handle(TodoItemCompletedEvent notification, CancellationToken cancellationToken)
L16: {

## app/src/Application/TodoLists/Commands/CreateTodoList/CreateTodoList.cs

L14: public class CreateTodoListCommandHandler : IRequestHandler<CreateTodoListCommand, int>
L15: {
L23: public async Task<int> Handle(CreateTodoListCommand request, CancellationToken cancellationToken)
L24: {

## app/src/Application/TodoLists/Commands/CreateTodoList/CreateTodoListCommandValidator.cs

L5: public class CreateTodoListCommandValidator : AbstractValidator<CreateTodoListCommand>
L6: {
L21: public async Task<bool> BeUniqueTitle(string title, CancellationToken cancellationToken)
L22: {

## app/src/Application/TodoLists/Commands/DeleteTodoList/DeleteTodoList.cs

L7: public class DeleteTodoListCommandHandler : IRequestHandler<DeleteTodoListCommand>
L8: {
L16: public async Task Handle(DeleteTodoListCommand request, CancellationToken cancellationToken)
L17: {

## app/src/Application/TodoLists/Commands/UpdateTodoList/UpdateTodoList.cs

L15: public class UpdateTodoListCommandHandler : IRequestHandler<UpdateTodoListCommand>
L16: {
L24: public async Task Handle(UpdateTodoListCommand request, CancellationToken cancellationToken)
L25: {

## app/src/Application/TodoLists/Commands/UpdateTodoList/UpdateTodoListCommandValidator.cs

L5: public class UpdateTodoListCommandValidator : AbstractValidator<UpdateTodoListCommand>
L6: {
L21: public async Task<bool> BeUniqueTitle(UpdateTodoListCommand model, string title, CancellationToken cancellationToken)
L22: {

## app/src/Application/TodoLists/Queries/GetTodos/GetTodos.cs

L12: public class GetTodosQueryHandler : IRequestHandler<GetTodosQuery, TodosVm>
L13: {
L23: public async Task<TodosVm> Handle(GetTodosQuery request, CancellationToken cancellationToken)
L24: {

## app/src/Application/TodoLists/Queries/GetTodos/TodoItemDto.cs

L5: public class TodoItemDto
L6: {
L19: private class Mapping : Profile
L20: {

## app/src/Application/TodoLists/Queries/GetTodos/TodoListDto.cs

L5: public class TodoListDto
L6: {
L20: private class Mapping : Profile
L21: {

## app/src/Application/TodoLists/Queries/GetTodos/TodosVm.cs

L5: public class TodosVm
L6: {
L14: public class ColourDto
L15: {

## app/src/Application/WeatherForecasts/Queries/GetWeatherForecasts/GetWeatherForecastsQuery.cs

L5: public class GetWeatherForecastsQueryHandler : IRequestHandler<GetWeatherForecastsQuery, IEnumerable<WeatherForecast>>
L6: {
L13: public async Task<IEnumerable<WeatherForecast>> Handle(GetWeatherForecastsQuery request, CancellationToken cancellationToken)
L14: #pragma warning restore CS1998 // Async method lacks 'await' operators and will run synchronously
L15: {

## app/src/Application/WeatherForecasts/Queries/GetWeatherForecasts/WeatherForecast.cs

L3: public class WeatherForecast
L4: {

## app/src/Domain/Common/BaseAuditableEntity.cs

L3: public abstract class BaseAuditableEntity : BaseEntity
L4: {

## app/src/Domain/Common/BaseEntity.cs

L5: public abstract class BaseEntity
L6: {
L16: public void AddDomainEvent(BaseEvent domainEvent)
L17: {
L21: public void RemoveDomainEvent(BaseEvent domainEvent)
L22: {
L26: public void ClearDomainEvents()
L27: {

## app/src/Domain/Common/BaseEvent.cs

L5: public abstract class BaseEvent : INotification
L6: {

## app/src/Domain/Common/ValueObject.cs

L4: public abstract class ValueObject
L5: {
L6: protected static bool EqualOperator(ValueObject left, ValueObject right)
L7: {
L16: protected static bool NotEqualOperator(ValueObject left, ValueObject right)
L17: {
L21: protected abstract IEnumerable<object> GetEqualityComponents();
L23: public override bool Equals(object? obj)
L24: {
L34: public override int GetHashCode()
L35: {

## app/src/Domain/Constants/Roles.cs

L3: public abstract class Roles
L4: {

## app/src/Domain/Entities/TodoItem.cs

L3: public class TodoItem : BaseAuditableEntity
L4: {

## app/src/Domain/Entities/TodoList.cs

L3: public class TodoList : BaseAuditableEntity
L4: {

## app/src/Domain/Events/TodoItemCompletedEvent.cs

L3: public class TodoItemCompletedEvent : BaseEvent
L4: {

## app/src/Domain/Exceptions/UnsupportedColourException.cs

L3: public class UnsupportedColourException : Exception
L4: {

## app/src/Domain/ValueObjects/Colour.cs

L3: public class Colour(string code) : ValueObject
L4: {
L5: public static Colour From(string code)
L6: {
L43: public override string ToString()
L44: {
L62: protected override IEnumerable<object> GetEqualityComponents()
L63: {

## app/src/Infrastructure/Data/ApplicationDbContext.cs

L10: public class ApplicationDbContext : IdentityDbContext<ApplicationUser>, IApplicationDbContext
L11: {
L18: protected override void OnModelCreating(ModelBuilder builder)
L19: {

## app/src/Infrastructure/Data/ApplicationDbContextInitialiser.cs

L12: public static class InitialiserExtensions
L13: {
L14: public static async Task InitialiseDatabaseAsync(this WebApplication app)
L15: {
L25: public class ApplicationDbContextInitialiser
L26: {
L40: public async Task InitialiseAsync()
L41: {
L55: public async Task SeedAsync()
L56: {
L68: public async Task TrySeedAsync()
L69: {

## app/src/Infrastructure/Data/Configurations/TodoItemConfiguration.cs

L7: public class TodoItemConfiguration : IEntityTypeConfiguration<TodoItem>
L8: {
L9: public void Configure(EntityTypeBuilder<TodoItem> builder)
L10: {

## app/src/Infrastructure/Data/Configurations/TodoListConfiguration.cs

L7: public class TodoListConfiguration : IEntityTypeConfiguration<TodoList>
L8: {
L9: public void Configure(EntityTypeBuilder<TodoList> builder)
L10: {

## app/src/Infrastructure/Data/Interceptors/AuditableEntityInterceptor.cs

L9: public class AuditableEntityInterceptor : SaveChangesInterceptor
L10: {
L22: public override InterceptionResult<int> SavingChanges(DbContextEventData eventData, InterceptionResult<int> result)
L23: {
L29: public override ValueTask<InterceptionResult<int>> SavingChangesAsync(DbContextEventData eventData, InterceptionResult<int> result, CancellationToken cancellationToken = default)
L30: {
L36: public void UpdateEntities(DbContext? context)
L37: {
L57: public static class Extensions
L58: {
L59: public static bool HasChangedOwnedEntities(this EntityEntry entry) =>

## app/src/Infrastructure/Data/Interceptors/DispatchDomainEventsInterceptor.cs

L8: public class DispatchDomainEventsInterceptor : SaveChangesInterceptor
L9: {
L17: public override InterceptionResult<int> SavingChanges(DbContextEventData eventData, InterceptionResult<int> result)
L18: {
L25: public override async ValueTask<InterceptionResult<int>> SavingChangesAsync(DbContextEventData eventData, InterceptionResult<int> result, CancellationToken cancellationToken = default)
L26: {
L32: public async Task DispatchDomainEvents(DbContext? context)
L33: {

## app/src/Infrastructure/DependencyInjection.cs

L13: public static class DependencyInjection
L14: {
L15: public static void AddInfrastructureServices(this IHostApplicationBuilder builder)
L16: {

## app/src/Infrastructure/Identity/ApplicationUser.cs

L5: public class ApplicationUser : IdentityUser
L6: {

## app/src/Infrastructure/Identity/IdentityResultExtensions.cs

L6: public static class IdentityResultExtensions
L7: {
L8: public static Result ToApplicationResult(this IdentityResult result)
L9: {

## app/src/Infrastructure/Identity/IdentityService.cs

L9: public class IdentityService : IIdentityService
L10: {
L25: public async Task<string?> GetUserNameAsync(string userId)
L26: {
L32: public async Task<(Result Result, string UserId)> CreateUserAsync(string userName, string password)
L33: {
L45: public async Task<bool> IsInRoleAsync(string userId, string role)
L46: {
L52: public async Task<bool> AuthorizeAsync(string userId, string policyName)
L53: {
L68: public async Task<Result> DeleteUserAsync(string userId)
L69: {
L75: public async Task<Result> DeleteUserAsync(ApplicationUser user)
L76: {

## app/src/ServiceDefaults/Extensions.cs

L16: public static class Extensions
L17: {
L18: public static TBuilder AddServiceDefaults<TBuilder>(this TBuilder builder) where TBuilder : IHostApplicationBuilder
L19: {
L44: public static TBuilder ConfigureOpenTelemetry<TBuilder>(this TBuilder builder) where TBuilder : IHostApplicationBuilder
L45: {
L73: private static TBuilder AddOpenTelemetryExporters<TBuilder>(this TBuilder builder) where TBuilder : IHostApplicationBuilder
L74: {
L92: public static TBuilder AddDefaultHealthChecks<TBuilder>(this TBuilder builder) where TBuilder : IHostApplicationBuilder
L93: {
L101: public static WebApplication MapDefaultEndpoints(this WebApplication app)
L102: {

## app/src/Shared/Services.cs

L3: public static class Services
L4: {

## app/src/Web/ClientApp/src/api-authorization/auth.guard.ts

L10:  … class AuthGuard implements CanActivate {
L11: constructor(private authService: AuthService, private router: Router) {
L13: canActivate(_route: ActivatedRouteSnapshot, state: RouterStateSnapshot): Observable<boolean> {

## app/src/Web/ClientApp/src/api-authorization/auth.service.ts

L9:  … class AuthService {
L13: constructor(private usersClient: UsersClient) {
L15: initialize(): Observable<boolean> {
L23: login(email: string, password: string): Observable<void> {
L30: register(email: string, password: string): Observable<void> {
L34: logout(): Observable<void> {

## app/src/Web/ClientApp/src/api-authorization/authorize.interceptor.ts

L10:  … class AuthorizeInterceptor implements HttpInterceptor {
L11: constructor(private router: Router) {
L13: intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {

## app/src/Web/ClientApp/src/api-authorization/login/login.component.ts

L12:  … class LoginComponent {
L17: constructor(
L18: private authService: AuthService,
L19: private router: Router,
L20: private route: ActivatedRoute,
L21: private cdr: ChangeDetectorRef
L22: ) {
L24: async login() {

## app/src/Web/ClientApp/src/api-authorization/register/register.component.ts

L14:  … class RegisterComponent {
L23: get emailValid() {
L24: get passwordValid() {
L26: constructor(private authService: AuthService, private router: Router, private cdr: ChangeDetectorRef) {
L28: async register() {

## app/src/Web/ClientApp/src/app/app.component.ts

L9:  … class AppComponent {

## app/src/Web/ClientApp/src/app/app.module.ts

L22: export function getApiBaseUrl(): string {
L61:  … class AppModule {

## app/src/Web/ClientApp/src/app/app.server.module.ts

L10:  … class AppServerModule {

## app/src/Web/ClientApp/src/app/counter/counter.component.ts

L9:  … class CounterComponent {
L12: public incrementCounter() {

## app/src/Web/ClientApp/src/app/fetch-data/fetch-data.component.ts

L9:  … class FetchDataComponent {
L12: constructor(private client: WeatherForecastsClient, private cdr: ChangeDetectorRef) {

## app/src/Web/ClientApp/src/app/home/home.component.ts

L9:  … class HomeComponent {

## app/src/Web/ClientApp/src/app/nav-menu/nav-menu.component.ts

L12:  … class NavMenuComponent {
L15: constructor(private authService: AuthService, private router: Router) {
L17: logout(event: Event): void {

## app/src/Web/ClientApp/src/app/theme-toggle/theme-toggle.component.ts

L10:  … class ThemeToggleComponent {
L11: constructor(public themeService: ThemeService) {
L29: cycle(): void {

## app/src/Web/ClientApp/src/app/theme.service.ts

L3: export type Theme = 'auto' | 'light' | 'dark';
L6:  … class ThemeService {
L11: constructor() {
L18: setTheme(value: Theme): void {
L24: private applyTheme(theme: Theme): void {

## app/src/Web/ClientApp/src/app/todo/todo.component.ts

L15:  … class TasksComponent implements OnInit {
L36: constructor(
L37: private listsClient: TodoListsClient,
L38: private itemsClient: TodoItemsClient
L39: ) {
L43: ngOnInit(): void {
L58: remainingItems(list: TodoListDto): number {
L62: showNewListDialog(): void {
L69: newListCancelled(): void {
L75: addList(): void {
L102: showListOptionsDialog(): void {
L111: closeListOptionsDialog(): void {
L116: updateListOptions(): void {
L129: confirmDeleteList(): void {
L134: closeDeleteListDialog(): void {
L138: deleteListConfirmed(): void {
L152: showItemDetailsDialog(item: TodoItemDto): void {
L158: closeItemDetailsDialog(): void {
L164: updateItemDetails(): void {
L191: startAddingItem(): void {
L196: cancelNewItem(): void {
L201: commitNewItem(): void {
L221: editItem(item: TodoItemDto, inputId: string): void {
L227: cancelEdit(): void {
L234: updateItem(item: TodoItemDto): void {
L263: deleteItem(item: TodoItemDto): void {

## app/src/Web/ClientApp/src/app/weather/weather.component.ts

L10:  … class WeatherComponent {
L15: constructor(private client: WeatherForecastsClient, private cdr: ChangeDetectorRef) {

## app/src/Web/ClientApp/src/main.ts

L7: export function getBaseUrl() {

## app/src/Web/DependencyInjection.cs

L9: public static class DependencyInjection
L10: {
L11: public static void AddWebServices(this IHostApplicationBuilder builder)
L12: {
L36: public static void AddKeyVaultIfConfigured(this IHostApplicationBuilder builder)
L37: {

## app/src/Web/Endpoints/TodoItems.cs

L9: public class TodoItems : IEndpointGroup
L10: {
L11: public static void Map(RouteGroupBuilder groupBuilder)
L12: {
L21: [EndpointSummary("Create a new Todo Item")]
L22: [EndpointDescription("Creates a new todo item using the provided details and returns the ID of the created item.")]
L23: public static async Task<Created<int>> CreateTodoItem(ISender sender, CreateTodoItemCommand command)
L24: {
L30: [EndpointSummary("Update a Todo Item")]
L31: [EndpointDescription("Updates the specified todo item. The ID in the URL must match the ID in the payload.")]
L32: public static async Task<Results<NoContent, BadRequest>> UpdateTodoItem(ISender sender, int id, UpdateTodoItemCommand command)
L33: {
L42: [EndpointSummary("Update Todo Item Details")]
L43: [EndpointDescription("Updates the detail fields of a specific todo item. The ID in the URL must match the ID in the payload.")]
L44: public static async Task<Results<NoContent, BadRequest>> UpdateTodoItemDetail(ISender sender, int id, UpdateTodoItemDetailCommand command)
L45: {
L53: [EndpointSummary("Delete a Todo Item")]
L54: [EndpointDescription("Deletes the todo item with the specified ID.")]
L55: public static async Task<NoContent> DeleteTodoItem(ISender sender, int id)
L56: {

## app/src/Web/Endpoints/TodoLists.cs

L9: public class TodoLists : IEndpointGroup
L10: {
L11: public static void Map(RouteGroupBuilder groupBuilder)
L12: {
L21: [EndpointSummary("Get all Todo Lists")]
L22: [EndpointDescription("Retrieves all todo lists along with their items.")]
L23: public static async Task<Ok<TodosVm>> GetTodoLists(ISender sender)
L24: {
L30: [EndpointSummary("Create a new Todo List")]
L31: [EndpointDescription("Creates a new todo list using the provided details and returns the ID of the created list.")]
L32: public static async Task<Created<int>> CreateTodoList(ISender sender, CreateTodoListCommand command)
L33: {
L39: [EndpointSummary("Update a Todo List")]
L40: [EndpointDescription("Updates the specified todo list. The ID in the URL must match the ID in the payload.")]
L41: public static async Task<Results<NoContent, BadRequest>> UpdateTodoList(ISender sender, int id, UpdateTodoListCommand command)
L42: {
L50: [EndpointSummary("Delete a Todo List")]
L51: [EndpointDescription("Deletes the todo list with the specified ID.")]
L52: public static async Task<NoContent> DeleteTodoList(ISender sender, int id)
L53: {

## app/src/Web/Endpoints/Users.cs

L8: public class Users : IEndpointGroup
L9: {
L10: public static void Map(RouteGroupBuilder groupBuilder)
L11: {
L17: [EndpointSummary("Log out")]
L18: [EndpointDescription("Logs out the current user by clearing the authentication cookie.")]
L19: public static async Task<Results<Ok, UnauthorizedHttpResult>> Logout(SignInManager<ApplicationUser> signInManager, [FromBody] object empty)
L20: {

## app/src/Web/Endpoints/WeatherForecasts.cs

L6: public class WeatherForecasts : IEndpointGroup
L7: {
L8: public static void Map(RouteGroupBuilder groupBuilder)
L9: {
L15: [EndpointSummary("Get Weather Forecasts")]
L16: [EndpointDescription("Retrieves a list of weather forecasts for the next few days.")]
L17: public static async Task<Ok<IEnumerable<WeatherForecast>>> GetWeatherForecasts(ISender sender)
L18: {

## app/src/Web/Infrastructure/ApiExceptionOperationTransformer.cs

L13: internal sealed class ApiExceptionOperationTransformer : IOpenApiOperationTransformer
L14: {
L15: public Task TransformAsync(OpenApiOperation operation, OpenApiOperationTransformerContext context, CancellationToken cancellationToken)
L16: {

## app/src/Web/Infrastructure/EndpointRouteBuilderExtensions.cs

L17: public static class EndpointRouteBuilderExtensions
L18: {
L20: public static RouteHandlerBuilder MapGet(this IEndpointRouteBuilder builder, Delegate handler, [StringSyntax("Route")] string pattern = "")
L21: {
L29: public static RouteHandlerBuilder MapPost(this IEndpointRouteBuilder builder, Delegate handler, [StringSyntax("Route")] string pattern = "")
L30: {
L38: public static RouteHandlerBuilder MapPut(this IEndpointRouteBuilder builder, Delegate handler, [StringSyntax("Route")] string pattern)
L39: {
L47: public static RouteHandlerBuilder MapPatch(this IEndpointRouteBuilder builder, Delegate handler, [StringSyntax("Route")] string pattern)
L48: {
L56: public static RouteHandlerBuilder MapDelete(this IEndpointRouteBuilder builder, Delegate handler, [StringSyntax("Route")] string pattern)
L57: {

## app/src/Web/Infrastructure/IEndpointGroup.cs

L10: public interface IEndpointGroup
L11: {
L18: static abstract void Map(RouteGroupBuilder groupBuilder);

## app/src/Web/Infrastructure/IdentityApiOperationTransformer.cs

L13: internal sealed class IdentityApiOperationTransformer : IOpenApiOperationTransformer
L14: {
L29: public Task TransformAsync(OpenApiOperation operation, OpenApiOperationTransformerContext context, CancellationToken cancellationToken)
L30: {

## app/src/Web/Infrastructure/MethodInfoExtensions.cs

L5: public static class MethodInfoExtensions
L6: {
L14: public static bool IsAnonymous(this MethodInfo method) =>
L22: public static void AnonymousMethod(this IGuardClause guardClause, Delegate input)
L23: {

## app/src/Web/Infrastructure/ProblemDetailsExceptionHandler.cs

L13: public class ProblemDetailsExceptionHandler : IExceptionHandler
L14: {
L15: public async ValueTask<bool> TryHandleAsync(HttpContext httpContext, Exception exception, CancellationToken cancellationToken)
L16: {

## app/src/Web/Infrastructure/WebApplicationExtensions.cs

L5: public static class WebApplicationExtensions
L6: {
L12: public static WebApplication MapEndpoints(this WebApplication app, Assembly assembly)
L13: {

## app/src/Web/Services/CurrentUser.cs

L7: public class CurrentUser : IUser
L8: {

