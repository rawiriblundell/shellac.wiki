Raw list of functions:

>>>>>>>>> args
argsparse_use_environment_variables() {
argsparse_are_environment_variables_enabled() {
argsparse_option_environment_variable_name() {
argsparse_option_environment_variable() {
argsparse_set_option_from_environment_value() {
__argsparse_parse_options_env_and_defaults() {
__argsparse_index_of() {
__argsparse_join_array() {
__argsparse_max_length() {
__argsparse_is_array_declared() {
__argsparse_has_array_item() {
argsparse_option_to_identifier() {
__argsparse_values_array_identifier() {
__argsparse_optstring_has_short() {
argsparse_set_option_property() {
argsparse_has_option_property() {
argsparse_short_to_long() {
__argsparse_check_declaration_conflict() {
argsparse_use_option() {
argsparse_option_description() {
argsparse_check_option_type() {
__argsparse_usage_short_line_management() {
argsparse_usage_short() {
argsparse_describe_parameters() {
argsparse_usage_long() {
argsparse_usage() {
argsparse_set_option_without_value() {
argsparse_set_option_with_value() {
argsparse_get_cumulative_array_name() {
argsparse_set_cumulative_option() {
argsparse_set_cumulativeset_option() {
argsparse_set_alias() {
argsparse_set_option() {
argsparse_allow_no_argument() {
argsparse_minimum_parameters() {
argsparse_maximum_parameters() {
argsparse_use_environment_variables() {
argsparse_are_environment_variables_enabled() {
argsparse_option_environment_variable_name() {
argsparse_option_environment_variable() {
argsparse_set_option_from_environment_value() {
__argsparse_parse_options_env_and_defaults() {
__argsparse_check_requires() {
__argsparse_check_missing_options() {
__argsparse_parse_options_prepare_exclude() {
__argsparse_parse_options_check_exclusions() {
__argsparse_set_option() {
__argsparse_parse_options_valuecheck() {
__argsparse_parse_options_no_usage() {
argsparse_parse_options() {
argsparse_is_option_set() {
argsparse_report() {
usage() {
set_option_help() {
function opts() {
function opt_name() {
function var_name() {
function short_name() {
function opt_type() {
function negated() {
function opts_eval() {
function puts() {
function opts_declare() {
function store_var() {
function opt_value() {
function set_var() {
function set_array() {
function set_flag() {
function opts_parse() {
function opts_join_assignment() {
function opt() {
function opt_type() {
function opt_var() {
function opt_array() {
function opt_flag() {
opt_count() {
shlib_expr_cmd() {
_flags_debug() {
_flags_info() {
_flags_warn() {
_flags_error() {
_flags_fatal() {
flags_loggingLevel() { echo ${__flags_level}; }
flags_setLoggingLevel() {
_flags_getopt_vers() {
_flags_define() {
_flags_underscoreName() {
_flags_genOptStr() {
_flags_getFlagInfo() {
_flags_itemInList() {
_flags_columns() {
_flags_validBool() {
_flags_validFloat() {
_flags_validInt() {
_flags_getoptStandard() {
_flags_getoptEnhanced() {
_flags_parseGetopt() {
_flags_math() {
_flags_strlen() {
_flags_useBuiltin() { return ${__FLAGS_USE_BUILTIN}; }
DEFINE_boolean() { _flags_define ${__FLAGS_TYPE_BOOLEAN} "$@"; }
DEFINE_integer() { _flags_define ${__FLAGS_TYPE_INTEGER} "$@"; }
FLAGS() {
flags_getoptInfo() {
flags_getoptIsEnh() {
flags_getoptIsStd() {
flags_help() {
flags_reset() {
>>>>>>>>> array
getArrayIndex() {
array_insert() {
array_join() {
array_shift() {
array_slice() {
toarray() {
>>>>>>>>> core
debug_trap_err() {
debug_err_handler() {
debug() {
step() {
no_ctrl_c() {
_no_ctrl_c() {
prevent_path_recursion() {
die() {
die() {
die() {
exec_cmd() {
is() {
is_function() {
is_gitdir() {
is_set() {
log_info() {
log_error() {
log_warn() {
logmsg() {
status() {
status_true() {
status_false() {
var_is_set() { [ "${1+x}" = "x" ] && [ "${#1}" -gt "0" ]; }     # set and not null
var_is_unset() { [ -z "${1+x}" ]; }                             # unset
var_is_empty() { [ "${1+x}" = "x" ] && [ "${#1}" -eq "0" ]; }   # set and null
var_is_blank() { var_is_unset "${1}" || var_is_empty "${1}"; }  # unset, or set and null
>>>>>>>>> goodies
8ball() {
loading_animation() {
start_loading_animation() {
stop_loading_animation() {
loading_animation() { tput civis ; while true ; do for frame in "${active_loading_animation[@]}" ; do printf "\r%s" "${frame}" ; sleep "${loading_animation_frame_interval}" ; done ; done ; }
start_loading_animation() { loading_animation & loading_animation_id="${!}" ; }
stop_loading_animation() { kill "${loading_animation_id}" &> /dev/null ; printf "\n" ; tput cnorm ; }
active_loading_animation=("${classic[@]}") ; loading_animation_frame_interval="${active_loading_animation[0]}" ; unset "active_loading_animation[0]" ; trap stop_loading_animation SIGINT ; loading_animation() { tput civis ; while true ; do for frame in "${active_loading_animation[@]}" ; do printf "\r%s" "${frame}" ; sleep "${loading_animation_frame_interval}" ; done ; done ; } ; start_loading_animation() { loading_animation & loading_animation_id="${!}" ; } ; stop_loading_animation() { kill "${loading_animation_id}" &> /dev/null ; printf "\n" ; tput cnorm ; }
rol() {
quarter_round() {
c() {
double_round() {
twenty_rounds() {
le() {
one_block() {
dehex() {
chacha20() {
test_vector() {
_larson_reset() {
half_larson() {
full_larson() {
begin_spinner() {
end_spinner() {
>>>>>>>>> json
grep: json/docs: Is a directory
grep: json/examples: Is a directory
json_die() {
json_exception() {
json_open() {
json_close() {
json_comma() {
json_decomma() {
json_sanitise() {
json_sanitize() {
json_require() {
json_gettype() {
json_open_arr() {
json_close_arr() {
json_append_arr() {
json_open_obj() {
json_close_obj() {
json_append_obj() {
json_escape_str() {
json_str() {
json_append_str() {
json_num() {
json_append_num() {
json_bool() {
json_append_bool() {
json_auto() {
json_append_auto() {
json_from_dkvp() {
json_foreach() {
json_readloop() {
json_timestamp() {
>>>>>>>>> misc
#       eval "${coreutil}() { command \"g${coreutil}\"  \"\${*}\"; }"
strict_euopipefail() {
strict_nowhitesplitting() {
safe() {
>>>>>>>>> net
cidr_prefix_to_mask() {
# cdr2mask () {
cidr_prefix_table() {
format_http_code_description () {
return_http_code_status () {
curl_do () {
curl_download () {
curl_check () {
curl_upload () {
curl_delete () {
get_dns() {
get_gateway() {
get_ip() {
_sanitise_mac_addr() {
get_mac() {
get_next_port() {
get_sourceforge() {
validate_git_url () {
git_do () {
quiet_git_do () {
hash_newest_git_commit () {
git_clone_over () {
git_update_into () {
git_acquire () {
git_acquire_all () {
get_newest_commit_date() {
gcd() {
delete-branch() {
git() {
explain_http_status_code() {
ipv4_validate_addr() {
probe-port() {
probe-ssh() {
portcheck() {
format_s3_url () {
read_s3_listing_xml () {
s3_do () {
s3_download () {
s3_check () {
s3_upload () {
s3_create () {
s3_copy () {
s3_delete () {
curl_list_s3 () {
s3_list () {
ssh-fingerprint() {
get-as-numbers() {
get-asn-attr() {
test-internet() {
software
api
>>>>>>>>> numbers
2dp() {
average() {
calc() { bc -l <<< "${*
ceiling() {
date() {
convert_time_to_epoch() {
dst() {
floor() {
get_epoch() { printf -- '%d\n' "${EPOCHSECONDS}"; }
get_epoch() { printf '%(%s)T\n' -1; }
get_epoch() { date -u +%s; }
get_epoch() { perl -e 'print($^T."\n");'; }
# Alternative
get_epoch() { curl -s -m 1 http
get_epoch() {
epochdays() {
int() {
ldaptime_to_epoch() {
random_seed() {
random_lcg() {
random_xorshift128plus() {
randInt() {
range() {
range() {
round() {
semver_to_int() {
# semver_to_int() {
sum() {
timestamp() {
trunc() {
>>>>>>>>> openssl
# extract_cert_bundle() {
convert_cer_to_crt() {
convert_crt_to_pem() {
convert_p12_to_pem() {
convert_pem_to_crt() {
convert_pem_to_p12() {
convert_pem_to_ppk() {
convert_ppk_to_pem() {
key_to_hpkp_pin() {
ssl_connect () {
ssl_decrypt() {
ssl_encrypt() {
validate_cert() {
view_certificate () {
view_csr () {
view_csr_modulus() {
view_key () {
view_key_modulus() {
view_pkcs12 () {
website_to_hpkp_pin() {
>>>>>>>>> shell
grep: shell/*: No such file or directory
>>>>>>>>> sys
brew_is_installed() {
get_cpu_slots() {
get_cpu_cores() {
get_cpu_threads() {
get_cpu_count() {
get_cpu_mhz() {
get_cpu_manufacturer() {
get_cpu_model() {
get_cpu() {
get_child_pids() {
get-memory-size() {
get_shell() {
get_terminal_size() {
get-virtual-status() {
is-azure() {
is-aws() {
Fn_getVirt() {
host2ip() {
get_mounts() {
get_nics() {
get_uptime() {
get_uptime() {
get_uptime() {
get_uptime() {
get_uptime() {
get_uptime() {
get_uptime() {
fix_broken_links () {
install_deb_package () {
install_rpm_package () {
install_debian_packages () {
install_redhat_packages () {
install_platform_packages () {
format_platform_description () {
is_debian_like () {
is_redhat_like () {
detect_os () {
detect_arch () {
bashmenot_internal_detect_linux_label () {
bashmenot_internal_detect_linux_version () {
detect_platform () {
svc_start() {
svc_restart() {
svc_status() {
get-service-enabled() {
get-service-active() {
svc_start() {
svc_restart() {
svc_status() {
svc_start() {
svc_restart() {
svc_status() {
svc_start() {
svc_restart() {
svc_status() {
get_virt_type() {
>>>>>>>>> text
str_append() {
append() {
carve() {
tolower() {
tolower() {
toupper() {
toupper() {
str_altcaps() {
altcaps() {
str_chomp() {
chomp() {
str_chop() {
chop() {
chr() {
csvwrap() {
first() {
str_first() {
get_greeting() {
_str_hash_not_found() {
_str_hash_failed() {
_str_hash_sha512() {
_str_hash_sha384() {
_str_hash_sha256() {
_str_hash_sha224() {
_str_hash_sha1() {
_str_hash_md5() {
str_hash() {
helmet() {
_hr_width_helper() {
hr() {
# hr() {
_select_random_color() {
str_indent() {
indent() {
last() {
str_last() {
str_len() {
strlen() {
connectssh() {
filter_first () {
filter_not_first () {
filter_last () {
filter_not_last () {
filter_matching () {
filter_not_matching () {
match_at_most_one () {
match_at_least_one () {
match_exactly_one () {
strip_trailing_newline () {
str_ltrim() {
ltrim() {
c2n() {
n2c() { paste -sd ',' "${1
n2s() { paste -sd ' ' "${1
printOut() {
printAuto() {
printOK() {
printWarn() {
printCrit() {
printDebug() {
printLong() {
str_ntrim() {
ntrim() {
ord() {
str_padding() {
str_prepend() {
prepend() {
_pretty_select_random_color() {
pretty () {
printline() {
str_quote() {
str_repeat() {
str_replace() {
rot13 () {
str_rtrim() {
rtrim() {
scroll() {
str_shuffle() {
str_split() {
str_len() {
strlen() {
text_behead() {
text_blink() {
text_bold() {
text_c2n() {
text_center() {
text_faint() {
text_hr() {
text_indent() {
text_invert() {
text_italic() {
text_n2c() { paste -sd ',' "${1
text_n2s() { paste -sd ' ' "${1
text_printline() {
text_strike() {
text_trim() {
text_underline() {
text_wordwrap() {
text_fg() {
text_bg() {
text_rgb.fg() {
text_rgb.bg() {
text_capitalise-string() {
text_capitalise-string() {
text_capitalise() {
text_tolower() {
text_toupper() {
strtohex() {
str_trim() {
trim() {
str_strip() {
strip() {
_uuid_randchars() {
_uuid_getmac() {
_uuid_getnode() {
_uuid_clockseq() {
_uuid_format() {
_uuid_gettime() {
uuid_nil() {
uuid_v1() {
uuid_v2() {
uuid_v4() {
uuid_hash() {
uuid_v6() {
uuid_v7() {
uuid_v8() {
uuid_pseudo() {
uuid_gen() {
zeropad_right() {
>>>>>>>>> units
_temp_number_validation() {
c_to_f() {
f_to_c() {
f_to_k() {
k_to_f() {
>>>>>>>>> users
get_gid() {
get_passwd_state() {
get_system_accounts() {
get_system_uids() {
get_user_uids() {
>>>>>>>>> utils
get_absolute_path() {
rolesetup() {
basename() {
bool() {
confirm() {
confirm() {
dirname() {
dos2unix() {
compress() {
extract() {
fetch_sourceforge() {
software
fetch() {
get_tmp_file () {
get_tmp_dir () {
get_size () {
get_modification_time () {
get_modification_time () {
get_dir_path () {
get_dir_name () {
get_link_path () {
get_link_path () {
find_tree () {
find_added () {
find_changed () {
find_not_changed () {
find_removed () {
compare_tree () {
expand_glob () {
newest() {
genpasswd() {
genphrase() {
get_command() {
get-cmd() {
get_hash () {
hash_tree () {
swaphogs() {
what() {
mapfile() {
#   mapfilehelp() {
#   mapfile() {
puts() {
# puts() {
readlink_f() {
realpath.dirname() { REPLY=.; ! [[ $1 =~ /+[^/]+/*$|^//$ ]] || REPLY="${1%${BASH_REMATCH[0]}}"; REPLY=${REPLY
realpath.follow() {
realpath.absolute() {
realpath.canonical() {
realpath.relative() {
repeat() {
retry() {
rev() {
seq() {
shuf() {
headOut() { head -n "${nCount}"; }
headOut() { cat -; }
stat_file() {
whoowns() {
get_file_age() {
tac() {
timeout() {
tput() {
ctput-null() { command tput "${@}" 2>/dev/null; }
ctput() { command tput "${@}"; }
validate_config() {