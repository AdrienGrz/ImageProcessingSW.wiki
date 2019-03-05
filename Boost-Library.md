# Filesystem:

### Define the namespace

namespace fs = boost::filesystem;

### get current working directory
std::string cwd = fs::current_path().generic_string();

cout << "current working dir is : " << cwd << endl;

### use relative path
fs::path relative_img_path = "Cpp_image_SW_3/images_test_input";

fs::path imput_img_dir = fs::absolute(relative_img_path, project_path);

cout << "img input path is " << imput_img_dir.string() << endl;

