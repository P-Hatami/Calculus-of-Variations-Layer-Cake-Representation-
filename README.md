# Calculus-of-Variations-Layer-Cake-Representation-
MATLAB script demonstrating the layer cake representation of L^p integrals. Includes numerical comparison with direct integration, visualization of the distribution function m_f(t), integrand p·t^{p−1}·m_f(t), and a layered area plot illustrating the lemma concept.
% Defining Functions and Parameters 

% Prompt user to enter a function as a string
f_input = inputdlg('Please enter a single-variable function in terms of x (e.g., x.^2 + 3*x):', 'Input Function');

% Convert the string to a function handle
f = str2func(['@(x) ' f_input{1}]);

domain = [0, 1];      % Integral Domain
p = 2;                % power
N = 10000;            % number of sample

% sampling domain
x = linspace(domain(1), domain(2), N);
fx = abs(f(x));

% Direct Integral Calculation ∫ |f(x)|^p dx
direct_integral = integral(@(x) abs(f(x)).^p, domain(1), domain(2));

% Integral Calculation Utilizing Cake Layer Representation
t_vals = linspace(0, max(fx), N);
dx = (domain(2) - domain(1)) / N;
m_vals = arrayfun(@(t) sum(fx > t) * dx, t_vals);
integrand = p * t_vals.^(p - 1) .* m_vals;
layercake_integral = trapz(t_vals, integrand);

% Representing Results
fprintf('Direct integral: %.6f\n', direct_integral);
fprintf('Layer cake lemma integral: %.6f\n', layercake_integral);
fprintf('Numerical difference: %.6e\n', abs(direct_integral - layercake_integral));

% Plot m_f(t)
figure;
plot(t_vals, m_vals, 'b', 'LineWidth', 2)
xlabel('t')
ylabel('m_f(t)')
title('Distribution function m_f(t)')
grid on

% Plot integrand p t^{p-1} m_f(t)
figure;
plot(t_vals, integrand, 'r', 'LineWidth', 2)
xlabel('t')
ylabel('p t^{p-1} m_f(t)')
title('Layer Cake Integrand')
grid on

% Define t levels (layers)
t_levels = linspace(0.1, 0.9, 9); % 9 layers

figure;
hold on
for i = 1:length(t_levels)
    t = t_levels(i);
    x_layer = x(fx > t);
    y_layer = ones(size(x_layer)) * t;
    area(x_layer, y_layer, 'FaceColor', [1-i/10, 0.2, 0.5], 'EdgeColor', 'none');
end
plot(x, fx, 'k', 'LineWidth', 2) % plot f(x)
xlabel('x')
ylabel('f(x)')
title('Layer Cake Visualization of f(x) = x')
grid on
hold off
